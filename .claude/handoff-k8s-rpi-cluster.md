# Handoff: klaster k8s na RPi5

Skondensowany handoff — stan na 2026-10-31. Pełna narracja diagnostyczna (sesja po sesji, ze ślepymi zaułkami)
żyje w historii gita tego pliku (`git log -p -- .claude/handoff-k8s-rpi-cluster.md`) — zakończone punkty są
stąd usuwane, nie archiwizowane w treści.

## Obecny stan (skrót)

14/14 node'ów fizycznych w klastrze, `kubeadm` (nie k3s, Kubernetes 1.36), Cilium 1.20.2 (CNI + Gateway API v1.6.2,
bez kube-proxy), MetalLB (L2), `local-path-provisioner`. Oba mikroserwisy (`app-candidates` x3 / `app-job-offers` x3,
jedna replika na node) + ich Postgresy wdrożone, dane załadowane (**200k candidates / 1,5M job offers / 10k
companies** od 2026-10-23: 1M z `data-generator` + 500k kopii z nowymi id, opis w README „Row counts”). Wywołania
`app-candidates` → `app-job-offers` idą z tokenem z **Ory Hydra** (pkt 11c). Stack observability:
Prometheus/Loki/Grafana/Headlamp/Hubble + Tempo w architekturze `tempo-distributed` (Kafka+RustFS). Ambient load
(`load-background`, k6) działa 24/7. Tabela node taintów/IP jest w `CLAUDE.md` (nie duplikować tutaj).

**Płytki D0/C1 rozdzielone wg ról:** 6× D0 → `master`, `observability-1/2/3`, `sso-1`, `worker-6` (1 replika
`app-candidates`); 8× C1 → `platform-1`, `db-1/2`, `worker-1..5`. `app-job-offers` ma `nodeAffinity`
`bcm2712-stepping=c1` (etykieta z `inventory.ini`, `cluster-init.yml`). Docelowo 15 płytek, plan w pkt 11b.

**Klaster stoi na `main`** (2026-11-15: podbicie zależności i `experiment/sso` zmergowane), obrazy appek i
`load-background` na `ea5e5a1` — pkt 11e. Poprzednie podbicie
zależności wdrożone w całości 2026-10-15: Cilium 1.20.2, Gateway API v1.6.2, Strimzi 1.3.0, Prometheus chart
29.37.0, Loki 18.15.1, tempo-distributed 3.12.0, otel-collector 0.162.0 (chart 0.176.0), Alloy 1.13.1, Grafana
13.1.8 (chart 13.6.0 — 13.2 ma regres z toastem „Unauthorized” dla anonimów, grafana/grafana#131876, poprawka
dopiero w 13.3). Kubernetes 1.36 → 1.37 świadomie poza tym podbiciem (osobna operacja).

**Zmierzony sufit (2026-11-02, z SSO): 2500 rps czyste** (10 min, 0% KO, p50/p95/p99 41/138/225 ms; przy 2100 rps
15/58/98 ms). Cel 2500 osiągnięty na 14 płytkach. Żadna warstwa nie pada, ale cała ścieżka jest na ~85%: workery
81–85%, `platform-1` (Gateway) 86%, `postgres-job-offers` 2,3 z 3. Cała historia zmian odtworzona krok po kroku od stanu bazowego (400rps):
`k8s-cluster/RPS-SCALING.md` — czytać przed każdą pracą nad skalowaniem, nie duplikować tutaj. Każdy krok stamtąd ma
swój lokalny branch `replay/*` (manifesty z gałkami + przypięte obrazy w rejestrze) — odtworzenie stanu to
`kubectl apply` manifestów z brancha. `make candidateSimulation` przeciw klastrowi sam robi wymuszony pełny GC w
appkach przed testem (`make k8s-gc`).

**Rozgrzewka po przebudowie/restarcie trwa ~2,5 h, nie 15-20 min** — te same dane i kod, każdy kolejny przebieg
lepszy (JIT, Cilium, nadrabianie Tempo/Kafki; dokładna przyczyna niezbadana). Mierzyć capacity dopiero na klastrze
stojącym kilka godzin.

## TODO / Next steps (w kolejności priorytetu)

1. **Otwarte po read modelu `job_offer_match` (zmergowany 2026-10-23, wynik w RPS-SCALING).**
   - **Pauzy GC w `app-job-offers` (JFR 2026-10-23, 2M, 120 s pod obciążeniem)** — JVM jedzie na **Serial GC**:
     ergonomia wybiera G1 dopiero od ≥2 CPU **i ≥1792 MB** pamięci, a kontener ma limit 1536Mi. Heap
     `-Xms384m -Xmx384m`: ~1,9 young GC/s, mediana pauzy 28,7 ms, **5,6% czasu JVM stoi** (stop-the-world, jednym
     wątkiem), a żądania w locie trzymają wtedy połączenia z puli. `app-candidates` ma ten sam heap i limit
     (niesprawdzone). Do zmierzenia osobno, 10-min run: `-XX:+UseParallelGC` albo `-XX:+UseG1GC` i/lub większy heap.
   - **Top 50 — odłożone** na lokalnym branchu `perf/job-offer-top50` (`b368387`, `771f80c`, `e3e8eeb`). Zamiast
     sztywnego limitu ma być paginacja (pkt 2). Dwa zapytania (ranking + szczegóły) były gorsze niż jedno.
   - Read model pod ciągłymi zapisami nie był mierzony — update czyści bity visibility map, index-only scan sięga
     wtedy do tabeli do następnego autovacuum. Przy dodawaniu zapisów ofert: test z zapisami w tle.
   - Dane na klastrze: 1,5M ofert (1M + 500k kopii) + tabela pomocnicza `bench_original_offer` (id oryginałów;
     kopie dokłada/usuwa skrypt z `job_offer_match.sync=off` + rebuild + vacuum).

2. **Paginacja wyników wyszukiwania zamiast sztywnego top 50 (dodane 2026-10-23).** Top 50 tylko ucina listę i nie
   da się dojść do dalszych ofert. Do zrobienia `page`/`size` w `POST /job-offers/search`, przekazywane z endpointu
   `app-candidates` przez Feign, w odpowiedzi strona + `totalElements`; ranking stabilny (`score` malejąco, potem
   `id`). Dwa warianty:
   - **W aplikacji** (sortowanie w pamięci, skip + limit) — prosta poprawka API, ale każda strona kosztuje tyle co
     pełne wyszukiwanie (żeby wiedzieć, co jest na stronie 3, trzeba wczytać i ocenić wszystkie dopasowania), więc
     wydajnościowo = top 50.
   - **W bazie** (score w SQL, `ORDER BY score DESC, id LIMIT/OFFSET`) — ma sens tylko, gdy kolumny potrzebne do
     score są w indeksie pokrywającym: ranking z samego indeksu, całe wiersze (z `description`) tylko dla jednej strony
     zamiast dla wszystkich dopasowań → krótszy czas trzymania połączenia. Koszt: scoring umiejętności (różnica
     seniority, kara za brak obowiązkowych) w SQL na tablicach, a CPU idzie do Postgresa, który przy 2M/2100 ma już
     2,5/3. Osobny eksperyment z pomiarem.
   Nie dzielić na dwa zapytania (ranking + szczegóły strony) — zmierzone na top 50 (`b368387`): każde native query to
   checkout z puli + stały narzut Hibernate/Spring Data, drugie zapytanie samo 13% CPU `app-job-offers`, KO 2M/2100
   7,98% vs 5,43% bez limitu. Pomiar top 50 (wariant „w aplikacji”, `771f80c`) jest w punkcie 1.

3. **Chaos monkey (dodane 2026-10-02).** Celowe zabijanie podów/node'ów pod obciążeniem, żeby sprawdzić odporność
   klastra i appek. Narzędzie do wyboru. Pamiętać o znanych ograniczeniach: twardy `podAntiAffinity` bez wolnego
   node'a (zastępczy pod zostaje `Pending`), Gatling po awarii node'a potrafi wisieć bez wysyłania ruchu.

4. **Autoscaling rozwala klaster — duży ruch od razu idzie na nierozgrzany JVM.** `app-candidates` HPA jest dlatego
   przypięty na sztywno 3 repliki. Świeży pod po scale-upie dostaje pełny udział ruchu od razu (brak LB slow-startu
   w Gateway API Cilium) i zimny JVM zapycha pulę Hikari / wybija circuit breaker Envoya. `prometheus-adapter` +
   metryka RPS zostają żywe, odblokowanie to zmiana jednej linijki w `k8s-cluster/manifests/candidates/hpa.yaml`.
   Do rozwiązania: albo Cilium dostanie `slow_start_config` (śledzić
   [cilium/cilium#43532](https://github.com/cilium/cilium/issues/43532) lub odpowiednik), albo rozgrzewka JVM
   przed przyjęciem ruchu (np. warmup w `startupProbe`/readiness, CDS/AOT cache). Ten sam mechanizm zimnego startu
   dotyczy każdego rolloutu — po deployu zawsze rozgrzewka przed pomiarem.

5. **Flamegraph `app-candidates` — co zjada tyle CPU (dodane 2026-10-02).** Appka tylko pobiera kandydata z bazy,
   woła `app-job-offers` przez Feign i zwraca wynik, a mimo to zużywa dużo CPU na request. Zdjąć flamegraph pod
   obciążeniem (np. async-profiler / JFR) i znaleźć gorące miejsca.

6. **Odporność na power cycle — nadal wymaga ręcznej interwencji.** Stan na 2026-09-24:
   - **Naprawione i potwierdzone po power cyclach 2026-09-23**: wyścig metryki JVM CPU (flat 0) — `MeterFilter.deny`
     (`60cdd0b`) działa, wszystkie 5 instancji raportuje poprawnie po restarcie; CoreDNS obie repliki na jednym
     node'zie (`257dbc8`, twardy anti-affinity).
   - **Otwarte — `failed to reserve container name`** po każdym pełnym power cyclu (static pody control-plane i
     zwykłe DaemonSety w `CreateContainerError`) — procedura ręczna z `ctr` w "Kluczowe pułapki → containerd".
     Trwałego fixu brak. Przy okazji sprawdzać `cilium-operator` (utrata leader election → CrashLoopBackOff).
   - **Otwarte — appki startują zanim Postgres jest gotowy** → `HikariPool ... connection has been closed`,
     503 na health, kilka restartów podów appek (samo się leczy, ale głośno; widoczne w `RESTARTS` 3-5 po każdym
     power cyclu). Do zrobienia: `startupProbe`/`initContainer` czekający na Postgresa, albo sprawdzić czy to
     wolniejszy boot node'ów bazodanowych.
   - **Otwarte — `tempo-block-builder` OOM na zaległościach Kafki** po dłuższym przestoju (offset spada poniżej
     retencji, catch-up nie mieści się w RAM `observability-1`). Obejście: reset offsetu grupy `block-builder`
     `--to-latest` (procedura w git history tego pliku, 2026-09-22). Trwale: krótsza retencja topicu
     `tempo-traces`, albo automatyczny reset przy starcie.
   - **Power cycle 2026-10-15** (`observability-1` wisiał od 2026-10-11 bez pinga i SSH, Kafka/Tempo 4 dni w
     `Terminating`): klaster wstał sam, bez `failed to reserve container name`; lag `block-builder` tylko 52 (bez
     resetu offsetu). `tempo-block-builder` i `entity-operator` utknęły w backoffie po starcie przed brokerem
     Kafki — wystarczyło usunąć pody.
   - Po każdym restarcie: `kubectl get pods -A | grep -v Running`, i pamiętać o rozgrzewce (patrz „Obecny stan”) —
     nie mierzyć wtedy capacity.

7. **Niezbadany pad sieciowy `worker-2` z 2026-09-23** (`journalctl -b -1`). Niskopriorytetowe, nie powtórzył się.

8. **Skoki opóźnień co ~40 s przy ~1500rps (zgłoszone 2026-09-23) — najpewniej Mac na baterii.** Nie odtworzyły się
   w sondzie w klastrze (2026-09-24), a 2026-09-27 identyczny objaw (wszystkie repliki naraz, RPS na serwerze spada
   i nadrabia, cykl ~30 s z fazą zależną od startu Gatlinga) okazał się pracą generatora na baterii — po podłączeniu
   zasilania zniknął. Wstecz niezweryfikowane; jeśli wróci przy Macu na AC — procedura sondy
   w git history tego pliku (2026-09-24).

10. **Brak zabezpieczenia przed rozjazdem `candidatesDataFile` vs. baza na klastrze** — od 2026-09-30 każdy
   `*load-data` (Compose/k8s/minikube) zawsze przeładowuje bazę, więc `data-generator/output/candidates/01-candidates.sql`
   po ostatnim uruchomieniu zawsze pasuje do bazy, na którą je załadowano. Ryzyko zostaje przy przełączaniu między
   środowiskami (plik z minikube vs. baza na RPi). Do rozważenia: krok w symulacji weryfikujący próbkę ID przed testem.

10a. **`CandidateGeneratorSpec` jest niestabilny** — nazwisko z apostrofem (np. `O'Hara`) generator zapisuje w mailu
   bez apostrofu, test tego nie uwzględnia. Losowo wywala `make generate-data`, a więc i `make k8s-load-data`
   (2026-09-28, jedno z pięciu przeładowań). Ponowne uruchomienie przechodzi.

11a. **Dashboardy Grafany na klastrze ładują się za wolno (zgłoszone 2026-10-04, problem „od dawna”).** Wykresy długo
   się wczytują. Nie badane — przyczyna nieznana. Na start: zmierzyć czas pojedynczych zapytań paneli (Query
   inspector w Grafanie albo `/api/ds/query` z pomiarem czasu) i porównać z obciążeniem Prometheusa/Loki
   (`prometheus-server`, `loki-0` — oba na `observability-2`, płytka D0).

11b. **Docelowy klaster: 15 płytek, cel 2500 rps (ustalone 2026-10-31).** User kończy rozbudowę na 15 Pi 5 —
   więcej płytek dla kolejnych rps „bez sensu”. 2500 rps to ostatni cel. 15. płytkę user kupuje w tygodniu od
   2026-11-02; będzie wolniejsza, czyli **D0** (sprawdzić: `Revision` `d04171`, `bcm2712d0-pinctrl`).
   - **Skład po zakupie: 8× C1 (Rev 1.0) + 7× D0 (Rev 1.1).** Liczby C1 nie da się zwiększyć — każda rola przeniesiona
     na D0 zwalnia C1 dla ścieżki requestu.
   - **Stan na 2026-10-31 (14 płytek):**
     | Płytka | Stepping | Rola |
     |---|---|---|
     | master | D0 | control plane |
     | observability-1..3 | D0 | observability |
     | sso-1 (`.60`) | D0 | Hydra + jej Postgres |
     | worker-6 (`.15`, `98:fe:54:45:3a:73`, była sso-2) | D0 | 1 replika `app-candidates` |
     | platform-1 | C1 | Gateway (cilium-envoy), MetalLB, registry, load-background |
     | db-1, db-2 | C1 | Postgres candidates / job-offers |
     | worker-1..5 | C1 | 2× `app-candidates`, 3× `app-job-offers` (`nodeAffinity` `bcm2712-stepping=c1`) |
     Etykieta node'a `bcm2712-stepping=c1|d0` pochodzi z `bcm2712_stepping` w `inventory.ini` (`cluster-init.yml`).
   - **Obciążenie przy ~1925 rps** (10 min, 2026-10-31, jeszcze 2 repliki job-offers). Przeliczone na
     2500 rps liniowo, tylko jako szacunek:
     | Rola | Teraz | ~2500 rps |
     |---|---|---|
     | `app-job-offers` | 2× ~2,9 CPU (limit 3, throttling 47–53%) — **sufit** | ~6,8 CPU → 3× ~2,3 |
     | `app-candidates` | 3× ~1,8 CPU (JVM ~60%) | 3× ~2,3; na D0 zmierzone +5% (2,0 przy 2100 rps) → ~2,4 na worker-6 |
     | platform-1 (Gateway) | 76% node'a: envoy 1,58 + agent cilium 1,16 + softirq 0,5 CPU | ~3,8 z 4 rdzeni — **następny sufit** |
     | db-2 (job-offers) | 49% | ~64% |
     | db-1 (candidates) | 20% | ~26% |
     | observability-1..3 | 11–19% | bez problemu |
     | master | 8% | bez problemu |
     | sso-1 | 2,6% (Hydra 0,0011 CPU, jej Postgres 0,015) | bez problemu |
   - **Po dodaniu worker-6 (3× job-offers): 2100 rps, 0% KO, p99 98 ms** — szczegóły w RPS-SCALING (2026-10-31).
     Candidates na D0 tylko ~5% droższy od C1 (2,0 vs 1,9 CPU). platform-1 75%, db-2 53%.
   - **2500 rps zmierzone 2026-11-02 na 14 płytkach: 0% KO, p99 225 ms** (szacunek z tabeli wyżej się sprawdził).
     Appki ~2,4 z 3 CPU (throttling 6–9%), workery 81–85%, platform-1 86% (envoy 1,74 + agent cilium 1,45),
     db-2 63%, Hydra 0,0012. Alloy na workerach throttlowany 34–37% — logi mogą się spóźniać pod tym ruchem.
     15. płytka da zapas, nie wyższy sufit — Gateway jest tak samo zajęty jak workery.
     **Fala 503 przy wygasaniu tokenu — naprawiona (`63252da`).** Wcześniejsze runy tego wieczoru: raz 0,45% KO
     (503 z Envoya), raz „przyczkało”. Przyczyna: Spring (`AuthorizedClientServiceOAuth2AuthorizedClientManager`)
     przy tokenie bliskim wygaśnięcia (60 s przed) pozwala każdemu requestowi pobrać własny → ~560 tokenów z Hydry
     w minutę → ~560 missów cache'u introspekcji w job-offers → Hydra 66–273 ms → ~6k requestów w locie → circuit
     breaker Envoya (1024, nie do zmiany w Cilium Gateway API) → 503. Teraz `TracedAuthorizedClientManager` puszcza
     jedno wywołanie do Hydry, reszta czeka na nie. Sprawdzone testem z TTL tokenu 5 min (Hydra `TTL_ACCESS_TOKEN`,
     potem przywrócone): ~1 token/min, 0×503. Diagnoza na przyszłość: `http_requests_total{endpoint="/oauth2/token"}`
     w Hydrze (okno `[1m]`, scrape ~30 s) i `envoy_cluster_upstream_cx_active` dla klastra candidates.
     Znany drobiazg: pojedyncze 500 „Connection reset” na keep-alive Feigna do job-offers (2 na 1,65M) — rzadkie,
     nieruszane.
     Screenshoty z runu z poprawką: `k8s-cluster/rps-history/2026-11-02-sso-2500/` (skrypt: headless Chrome przez
     CDP, panele `d-solo` 1000×380 ×2, ciemny motyw).
   - **Decyzja 2026-11-14: 15. płytka (D0) = `db-3` (`.52`) z `postgres-hydra`.** Hydra zostaje na `sso-1`, Gateway
     na C1 `platform-1`, żadna istniejąca płytka nie zmienia roli. `postgres-hydra` bierze ~0,015 CPU, więc D0 mu
     nie szkodzi; `postgres-candidates`/`postgres-job-offers` zostają na C1. Rozważone i odrzucone: `db-3` na C1
     (zamiana z `platform-1`) — Gateway (86% przy 2500 rps na C1) zszedłby na D0. Repo już przygotowane:
     `inventory.ini` (wpis `k8s-rpi-db-3`, **MAC do uzupełnienia**), `sso/postgres.yaml` (`nodeSelector` `db-3`,
     tolerancja `role=database`). Taint i etykieta `bcm2712-stepping` idą z grupy `k8s_database` w `cluster-init.yml`;
     nowej wartości taintu nie ma, więc DaemonSety nie wymagają zmian.
     Fizyczny układ (3×5, ustalony z userem):
     | | kol. 1 | kol. 2 | kol. 3 | kol. 4 | kol. 5 |
     |---|---|---|---|---|---|
     | A | master (D0) | observability-1 (D0) | db-1 (C1) | worker-1 (C1) | worker-4 (C1) |
     | B | sso-1 (D0) | observability-2 (D0) | db-2 (C1) | worker-2 (C1) | worker-5 (C1) |
     | C | platform-1 (C1) | observability-3 (D0) | db-3 (D0) | worker-3 (C1) | worker-6 (D0) |
     Kolumny: sterowanie/wejście, observability, bazy, Java ×2.
     **Przeniesienie `postgres-hydra`:** PVC `local-path` ma PV przypięty do `sso-1`, więc sam `kubectl apply` zostawi
     poda w `Pending`. Kolejność: `pg_dump` z obecnego poda → usunąć Deployment i PVC `postgres-hydra` → `make
     k8s-deploy-sso` (nowy PVC na `db-3`, Hydra robi `migrate sql up`) → `pg_restore` dumpa → restart Hydry. Bez
     restore'u: usunąć i ponownie zaaplikować Job `hydra-clients`, a potem zrestartować obie appki (stare tokeny
     przestaną przechodzić introspekcję po 60 s cache'u w `app-job-offers`).
     Po zmianie: 10-min test przy 2500 rps po rozgrzewce. Ogon wyznacza replika `app-candidates` na D0 `worker-6`
     (2026-11-14, po podbiciu zależności: ~2,6 z 3 CPU, throttling 18–25%; C1 ~2,25 CPU, ~1%).
   - Przy zmianie ról: nowe wartości taintów → tolerancje w pięciu DaemonSetach (`CLAUDE.md`), rezerwacje DHCP w
     Omadzie (wymagają restartu płytki), `known_hosts` po zmianie IP (stary klucz `.15` blokował SSH 2026-10-31).
   - Dołączenie płytki (zrobione tak dla worker-6, 2026-10-31): rezerwacja + nazwa klienta przez Omada Open API,
     restart płytki, wpis w `inventory.ini` (z `bcm2712_stepping`),
     `ansible-playbook ... playbook.yml --limit <host>`, `... cluster-init.yml --limit k8s-rpi-master,<host>`.

11c. **SSO: Ory Hydra (branch `experiment/sso`, 2026-10-26 – 2026-10-31, zmergowany do `main` 2026-11-13).** Opis
   działania w README („SSO”) i `CLAUDE.md`; wynik w RPS-SCALING (2026-10-31). Tu tylko to, czego tam nie ma:
   - Ustalenia z userem: SSO lekkie (**nie Keycloak**), walidacja tokenu **introspekcją w SSO, nie lokalnie** (bez
     JWT/JWKS). Cache introspekcji 60 s zaakceptowany 2026-10-28; 1 replika Hydry ma wystarczyć.
   - Hydra: `--dev` (bez tego nie przyjmuje issuera po HTTP), `LOG_LEVEL=warn` (info daje 2 linie/request), DSN z
     `max_conns=16` (domyślnie 2× CPU = 8). Tracing: OTLP/HTTP (Hydra nie ma gRPC) na 4318, `SAMPLING_RATIO=0`
     (eksportuje tylko spany z rodzicem). Metryki: adnotacje `prometheus.io/*` na podzie
     (`http_requests_total{app="hydra"}`, `http_requests_duration_seconds_bucket`).
   - Płytka `k8s-rpi-sso-1` (`98:fe:54:45:45:01`, D0, `.60`). Rezerwacje DHCP i nazwy klientów w Omadzie ustawiam
     przez Open API (credentiale w `~/dev/homeassistant/omada.env`, opis w README tamtego repo, rozdz. 10/10c). Kubelet
     nie ma przypiętego `node-ip` — po zmianie rezerwacji i restarcie płytki sam podejmuje nowy adres.
   - Pomiary bez cache'u (2026-10-26, Mac po Wi-Fi): 1 replika Hydry → sufit ~1350 rps (Hydra 2,5 CPU, p99
     introspekcji ~500 ms); 2 repliki → ~1340 rps, limit przeszedł na CPU `app-job-offers` (~4000 µs/request).
   - Pułapki znalezione po drodze:
     - Spring Security domyślnie owija każdy filtr w obserwację Micrometera (~11% CPU job-offers w JFR).
       `management.observations.enable.spring.security=false` nie wystarcza (`ObservationFilterChainDecorator` dalej
       ~3%) — dopiero bean `SecurityObservationSettings.noObservations()`.
     - Agent Java 2.32 wysyła `traceparent` z flagami `03`; Hydra v26.2.0 taki nagłówek ignoruje i zaczyna własny
       trace (`Level1TraceFlagsCustomizer` w `otel-metrics-filter`).
     - Bez timeoutu request przy wyłączonej Hydrze wisiał 137-270 s (timeout TCP systemu); teraz 2 s.
       Sprawdzone `kubectl scale --replicas=0`: requesty kończą się po ~2,0 s z 500 (job-offers zwraca 401).
     - Sync `Cache` przy awarii Hydry: requesty z tym samym tokenem próbowały po kolei (2, 4, 6 s) — stąd `AsyncCache`.
       `AsyncCache.get(key, Function)` woła loader w ForkJoinPool (bez kontekstu requestu) — dlatego loader zwraca
       własny `CompletableFuture`, a wywołanie Hydry idzie w wątku requestu.
     - Hikari keepalive (housekeeper, `isValid()` co ~2 min na bezczynne połączenie) robi osobne trace'y
       `<db>|postgres` bez requestu — w candidates częściej (pula 40×3 vs 10×3).
     - Świeżo wdrożone pody: pierwsze ~3 min ~1000 rps (JIT) — przed pomiarem rozgrzewka
       `maxRps=1800 stepDuration=1m ramps=3`.
   - Weryfikacja observability z `CLAUDE.md` (w tym linki logi ↔ trace) w Compose i na minikube zrobiona 2026-11-13
     razem z podbiciem zależności (pkt 11e) — wszystko przechodzi, spany Hydry dołączają do trace'u appki.

11e. **Podbicie zależności 2026-11-13 (branch `chore/dependency-upgrade`, zmergowany do `main` 2026-11-15).** Zrobione i sprawdzone w Compose i na
   minikube: Gradle 9.9.1, Spring Boot 4.1.2, Spring Cloud 2025.1.4, Flyway 13.12.2, Instancio 6.2.1, agent OTel
   2.33.1 (SDK 1.67.0), Postgres 18.7 (też manifesty k8s), Prometheus v3.16.0 / Grafana 13.3.1 (Compose), Loki
   3.7.10, Tempo 3.1.1, otel-collector 0.165.0 (obraz Compose), k6 2.4.0, grpc-health-probe v0.4.62.
   - SDK 1.67 zwraca no-op tracer, gdy `SdkTracerProvider` nie ma żadnego span processora — test musi go dodać.
   - Deprecacja `Configuration.setVisible` (Gradle 11) pochodzi z pluginu Gatlinga 3.16.0 (najnowszy) — czekać na
     jego nową wersję.
   - **Charty Helm** (podbite w `bootstrap.sh`/`minikube-bootstrap.sh` i nagłówkach values, `helm upgrade` na
     minikube przeszedł, observability OK): Cilium 1.20.2→1.20.4 (Envoy 1.37→1.39), Gateway API CRD v1.6.2→v1.6.3
     (to, co Cilium 1.20.3+ ma u siebie; v1.7.0 już jest, ale Cilium 1.20 go nie celuje), MetalLB 0.16.1→0.16.2,
     Strimzi 1.3.0→1.3.1 + Kafka 4.3.1→4.3.2 (`kafka-cluster.yaml`, `metadataVersion` bez zmian), prometheus
     29.37.0→29.47.2, Loki 18.15.1→21.2.3, tempo-distributed 3.12.0→3.29.0, otel-collector 0.176.0→0.178.3 (obraz
     0.165.0), Alloy 1.13.1→1.15.0, Grafana chart 13.6.0→14.4.1 + obraz 13.1.8→13.3.1 (poprawka #131892 jest w
     historii v13.3.1), Headlamp 0.45.0→0.46.0, prometheus-adapter 5.3.0→5.4.1.
     - Loki 20+: schemat values odrzuca nieznane klucze najwyższego poziomu — usunięty `minio:` z `values-loki.yaml`.
       Poza tym render 18 vs 21 z naszymi values różni się tylko obrazami.
     - tempo-distributed: anti-affinity distributor/querier/query-frontend z wymaganej na preferowaną (u nas bez
       znaczenia — komponenty i tak przypięte `nodeSelector`em).
   - **Wdrożone na klaster 2026-11-13** (`make k8s-bootstrap`, potem `IMAGE_TAG=deps-2026-11-13 make k8s-deploy`):
     wszystkie charty, CRD, Kafka 4.3.2, Postgresy 18.7, obrazy appek; weryfikacja observability z `CLAUDE.md` OK.
     Przetoczenie Cilium (DaemonSet, po 2 node'y) trwało ~15 min — w tym czasie pody na przetaczanych node'ach
     wiszą w `ContainerCreating`, a rejestr `.190` bywa nieosiągalny (push z Maca: `connection refused`/timeout —
     po ustabilizowaniu przeszedł sam). Przed bootstrapem appki chodziły na `token-dedup-1`, nie na `63252da` z
     manifestu.
   - **2026-11-15:** appki i `load-background` (k6 2.4.0) przepięte na sha `ea5e5a1`, weryfikacja observability OK.
   - **Testy po podbiciu (10 min, 0% KO):** 2100 rps — p50/p95/p99 13/49/81 ms (przed: 15/58/98). 2500 rps ×3 —
     28/110/270, 25/91/150, 27/96/163 ms (przed: 41/138/225). Pierwszy przebieg ~2 h po wdrożeniu miał szczyt 3,2 s:
     replika `app-candidates` na D0 `worker-6` przy 100% CPU, throttling 52%, pauzy młodego GC 32–43 ms (C1 ~10 ms).
     Kolejne przebiegi spokojniejsze, ale ta replika nadal ma ~2× dłuższy p99 niż repliki na C1.
   - Świadomie poza tym podbiciem: Kubernetes 1.36.4 → 1.37.2 (albo patch 1.36.6) — `kubeadm upgrade` node po
     node'zie, osobna operacja (`kubernetes_version` w `ansible/group_vars/all.yml`).

11d. **Monitoring Postgresa od środka na klastrze (dodane 2026-11-02, user: „warto zrobić”).** Dziś dashboard
   „Postgres Usage” na klastrze pokazuje tylko CPU/pamięć kontenera, pulę Hikari (widok appki) i dysk node'a, a
   „HTTP Monitoring” czasy zapytań z appek. Metryk `pg_*` w Prometheusie brak — `postgres_exporter` jest tylko w
   Compose (`compose.yml`, v0.20.1, README „Postgres”). Na k8s był dodany i wycofany w `a2f37c7` tylko dlatego, że
   prośba dotyczyła samego Compose — gotowy sidecar + adnotacje Service są w `a2f37c7^` (`git show a2f37c7^:k8s-cluster/manifests/{candidates,job-offers}/postgres.yaml`).
   - Co by dało: połączenia po stronie bazy wg stanu vs `max_connections` (150 w candidates), cache hit ratio,
     transakcje/s, blokady, deadlocki, rozmiar bazy, martwe krotki i ostatni autovacuum — zwłaszcza na
     `job_offer_match`, bo bez aktualnej visibility mapy index-only scan wraca do czytania tabeli (`CLAUDE.md`).
   - Opcjonalnie `pg_stat_statements` (najwolniejsze/najczęstsze zapytania): wymaga
     `shared_preload_libraries` → restart Postgresa i `CREATE EXTENSION`; sprawdzić koszt CPU przy 2500 rps.
   - Panele: wziąć z dashboardu Compose (te same nazwy metryk po przejściu przez collector — uwaga na dopisywane
     `_total`). Po wdrożeniu: 10-min test 2500 rps, czy exporter (scrape co 15 s) nie zabiera CPU z db-2 (~63%).

11f. **Nauka Kafki na tym projekcie (dodane 2026-12-06, propozycje — nic nie wybrane).**
   - **Ops na istniejącej Kafce** (`tempo-distributed`, `observability-1`): topiki/partycje/consumer groupy Tempo,
     consumer lag w Grafanie pod load testem, retencja i segmenty (por. OOM `block-builder` w pkt 6). Nie publikować
     tam eventów appek — `-1` już padał pod obciążeniem.
   - **a) `SearchPerformed` (na start):** `app-candidates` po `matching-offers` publikuje event (skille, lokalizacja,
     liczba wyników, top score), osobny konsument agreguje statystyki (top skille, wyszukiwania bez wyników).
     Producer (`acks`, batching, `linger.ms`), klucze/partycjonowanie, consumer groupy, rebalans, offsety. Ruch od
     razu z `load-background`/Gatlinga.
   - **b) Transactional outbox + Debezium (CDC z Postgresa)** w `app-job-offers` — porównanie z triggerami
     `job_offer_match` (ta sama transakcja vs eventual consistency).
   - **c) Powiadomienia „nowa oferta pasuje do kandydata”:** `JobOfferPublished` → odwrotne dopasowanie →
     powiadomienie. Idempotencja konsumenta, retry, DLQ, kolejność per klucz.
   - **Uwagi:** zrewidować decyzję o samplingu z 2026-09-28 (`CLAUDE.md` → „Trace sampling”: callback producera kończy
     się po local root → span ginie; konsument ma własny local root). Na start Kafka w `compose.yml` — na klastrze brak
     wolnego node'a. Obciążanie Kafki: `xk6-kafka` albo plugin Kafka do Gatlinga.
   - **CDC/CQRS — user chce się tym pobawić (2026-12-06).** `app-job-offers` to już CQRS w jednej bazie (model zapisu
     → `job_offer_match` przez triggery). Eksperyment: zasilić projekcję poza tą bazą przez Debezium (WAL → Kafka,
     zasób `KafkaConnect` w Strimzi) i porównać z triggerami (spójność, koszt zapisu, bulk load). Wymaga
     `wal_level=logical` (restart Postgresa); pilnować slotu replikacyjnego — stojący Debezium = WAL rośnie bez końca.
     Najlepiej na danych, które się zmieniają (pkt 11g).
   - **Gdzie broker na klastrze: `db-3`** (tylko `postgres-hydra`, ~0,015 CPU). Drugi zasób `Kafka` (np. `app-events`)
     w istniejącym operatorze Strimzi, na wzór `kafka/kafka-cluster.yaml`: 1 broker `dual-role`, `nodeAffinity`
     hostname `db-3`, toleracja `role=database`. Zapas: `sso-1`. Nie `observability-1`, `platform-1`, workery,
     `db-1/2`. Sprawdzić `Allocatable` pamięci `db-3`. Prawdziwy koszt to CPU producera w `app-candidates` (~2,4/3 przy
     2500 rps) — po wdrożeniu 10-min run 2500 rps vs ostatni wpis w RPS-SCALING.

11g. **Stały napływ ofert i kandydatów + retencja (dodane 2026-12-06, user chce zrobić).** Dziś dane są statyczne
   (jednorazowy `*load-data`). Cel: dane zmieniają się w sposób ciągły, ale nie rosną bez końca.
   - **Napływ:** ciągłe tworzenie nowych ofert i kandydatów (oraz zmiany istniejących — np. pensja, skille), w tempie do
     ustalenia. `app-job-offers` nie ma dziś endpointów zapisu (CLAUDE.md: bez CRUD) — trzeba zdecydować, czym pisać
     (nowe endpointy vs osobny writer), i dopisać to do opisu serwisu w CLAUDE.md.
   - **Retencja:** oferty po czasie → `status` nieaktywny (soft) i/lub hard delete; kandydaci — hard delete po czasie.
     Wybór soft vs hard do ustalenia; przy soft i tak docelowo kasować stare nieaktywne, żeby tabele nie rosły.
   - **Pułapki:** zapisy idą z `job_offer_match.sync` włączonym (triggery w transakcji zapisu), więc kosztują też
     `app-job-offers`/db-2. Update/delete czyści bity visibility map → index-only scan `idx_job_offer_match_search`
     sięga do tabeli do następnego autovacuum (niemierzone, pkt 1) — strojenie autovacuum na `job_offer_match`,
     pomiar 10-min 2500 rps z zapisami w tle. Usuwani kandydaci rozjeżdżają się z `candidatesDataFile` i z UUID-ami
     w `load-background` (404 zamiast wyszukiwań) — Gatling/k6 musi brać ID z żywej bazy albo kasować tylko
     kandydatów spoza puli testowej (por. pkt 10).
   - Daje realny strumień zmian pod CDC/Kafkę (pkt 11f) i realistyczny obraz read modelu pod zapisami.

12. Dalekie / niepriorytetowe: HA Postgresa (CloudNativePG/Patroni — `local-path` trzyma PV na dysku node'a),
   GitOps (ArgoCD/Flux), rozszerzenie `HTTPRoute`, dashboard I/O dysku Postgresa.

## Kluczowe pułapki / lekcje (żeby nie powtórzyć błędu)

### Automatyzacja / bootstrap
- **Operator Cilium 1.19.x nie startuje przy CRD Gateway API v1.6.x (2026-10-15)** — `TLSRoute` z kanału standard
  serwuje tylko `v1`, operator 1.19 szuka `v1alpha2` (`no matches for kind "TLSRoute" in version ... v1alpha2`,
  fatal). Pośredni krok 1.19.8 upadł na operatorze (agenty przeszły); pomogło od razu dokończenie na 1.20.2. Przy
  następnym takim skoku: CRD Gateway API podbijać dopiero razem z wersją Cilium, która je obsługuje.
- Alloy (DaemonSet na 12 node'ach) nie mieści się w `helm --wait --timeout 10m` — dać 20 min.
- **MinIO przestało publikować obrazy** (Docker Hub wrzesień 2026, quay.io 401 od 2026-10-03) — klaster jechał
  tylko na cache containerd. **2026-10-04 zastąpione RustFS** (`k8s-cluster/manifests/rustfs/`, `rustfs/rustfs:1.0.1`
  z Docker Hub, arm64). Bucket zakłada initContainer przez `mkdir` (RustFS traktuje katalog w `/data` jako bucket),
  bez `mc`. MinIO usunięte z klastra razem z PV i obrazami w cache (`observability-2`, `worker-3`, `worker-5`).
  Na węzłach nie ma `crictl` — obrazy usuwa się `ctr -n k8s.io images rm` (np. przez `kubectl debug node/...`).
  Tempo startujące przed RustFS restartuje kilka razy (`ListObjects` connection refused), potem wstaje samo.
- **`bootstrap.sh` instalował CRD Gateway API po Cilium** — `cilium-operator` sprawdza je raz przy starcie, więc na
  świeżym klastrze kontroler Gateway się nie włączał (`GatewayClass` `ACCEPTED=Unknown`, brak Service na `.100`).
  Wcześniejsze przebudowy pewnie trafiały na restart operatora przypadkiem. Naprawione 2026-10-03: CRD przed Cilium.
  Na żywym klastrze wystarcza `kubectl rollout restart deployment/cilium-operator -n kube-system`.
- **`prometheus-adapter` nie był w `bootstrap.sh`** (instalowany kiedyś ręcznie) — dopisany 2026-10-03.
- **Zmiana rezerwacji DHCP w Omadzie nie przestawia płytki, która już ma dzierżawę z puli dynamicznej** — po
  przetasowaniu 2026-10-03 trzy płytki wstały na `.201`-`.203`, `networkctl renew` tylko przedłużało dzierżawę;
  pomógł dopiero restart płytki. Weryfikacja: `arp -an` po pingu całej podsieci, porównanie MAC z `inventory.ini`.
  Po zamianie IP między płytkami odświeżyć `~/.ssh/known_hosts` (`ssh-keygen -R` + `ssh-keyscan`).
- **`GatewayClass "cilium"` nigdy nie był tworzony przez żaden skrypt** — istniał na klastrze tylko dzięki
  zapomnianemu ręcznemu krokowi sprzed pełnej automatyzacji. Ujawnione dopiero przy pełnym `kubeadm reset` +
  rebuild (2026-09-20): Gateway wisiał w `Pending`, MetalLB nie miał czego ogłaszać. Przyczyna: chart Cilium
  z `gatewayClass.create: auto` tworzy go tylko, gdy CRD Gateway API są widoczne przy instalacji. **Fix na stałe
  (2026-10-15)**: `gatewayClass.create: "true"` w `values-cilium.yaml` — chart zawsze go tworzy (wcześniej osobny
  `gatewayclass.yaml`, przez który `helm upgrade` do 1.19.8 odmówił przejęcia obiektu).
- **`podAntiAffinity` bez jawnego `namespaces` w `labelSelector` widzi tylko własny namespace** — cross-namespace
  reguła (np. `app-candidates` unikający `app-job-offers` w innym namespace) wygląda poprawnie skonfigurowana, ale
  cicho nigdy się nie odpala. Zawsze dopisywać jawną listę `namespaces`.
- **Twardy `podAntiAffinity` + ciasny budżet node'ów wymaga `maxSurge: 0`** w strategii rollout — domyślny
  `maxSurge: 25%` próbuje odpalić dodatkowy pod przy każdym rollout; z dokładnie jednym node'em na replikę nie ma
  dla niego miejsca i rollout się zakleszcza, aż ktoś ręcznie usunie stary pod.
- **`bootstrap.sh`: `kubectl apply -f <katalog>` na katalogu z `kustomization.yaml` w środku wybucha** (próbuje
  sparsować plik kustomize jako zwykły manifest) — wymieniać pliki po nazwie, nie aplikować całego katalogu.
- **`TRUNCATE ... CASCADE` w `load-data.sh` kasuje demo-seed Flywaya** — wiersze z migracji `V1_1`, której Flyway
  nigdy nie powtórzy (`flyway_schema_history` ma ją jako wykonaną). Dlatego skrypt po truncate odpala realny plik
  migracji (`V1_1__demo-data.sql`) przez `psql`, nie kopię jego treści. Schematu i `flyway_schema_history` nie rusza.
- **`load-data` bez przeładowania rozjeżdżał plik z bazą** (do 2026-09-28): skrypt generował nowe losowe UUID, a potem
  pomijał import niepustej bazy — load test szedł w 404. Teraz `*load-data` zawsze robi pełny przeładunek, a
  `*reload-data`/`--force` nie istnieją.
- **Lokalny `candidatesDataFile` łatwo rozjeżdża się cicho z bazą na klastrze** — Gatlingowy check
  (`status().in(200, 404)`) traktuje 404 jako sukces, więc test na nieaktualnych ID daje fałszywe "0% KO", nigdy
  faktycznie nie dotykając realnego matchingu. Zawsze weryfikować próbkę ID curl-em przed zaufaniem wynikom
  load-testu (patrz też pamięć `feedback_verify_loadtest_data`).
- **Eksperymentalne tagi obrazów budowane ręcznie (`docker build`/`push` z palca) nie przetrwają rebuildu
  rejestru** — commitować kod ZANIM się go długo testuje na klastrze, żeby `make k8s-deploy` zawsze był awaryjnym
  wyjściem po utracie rejestru.

- **`make k8s-load-data` sam generuje dane (`make generate-data`)** — bez `candidates=/jobOffers=/companies=`
  wraca do domyślnych 100k/50k/10k i cicho zmienia rozmiar zbioru na klastrze. Parametry przechodzą do
  zagnieżdżonego `make` przez `MAKEFLAGS`. Po przeładowaniu: `VACUUM ANALYZE` (osobnym `psql -c`, nie w jednym
  `-c` z innymi poleceniami — wtedy leci w transakcji i Postgres odmawia), i nowy plik ID do Gatlinga, bo
  kandydaci też dostają nowe UUID.

### minikube
- **Pełny dysk Docker Desktop wrócił 2026-10-22** (99%, Loki w Compose i na minikube „Ingester is shutting down”;
  Loki dławi WAL już od 90% zajętości dysku). Główny zjadacz: anonimowe wolumeny po starych `docker compose up`
  (~11,5 GB, `docker volume prune` — nazwane, w tym `minikube`, zostają). Po zwolnieniu miejsca Loki trzeba
  zrestartować (`docker compose restart loki` / `kubectl delete pod loki-0`), sam nie wraca. Lokalne obrazy
  `192.168.10.190:5000/*` celowo nieruszane (tagi bez SHA, np. `exp-*`, mogą być jedyną kopią).
- **Pełny dysk Docker Desktop zatrzymuje Loki po cichu (2026-10-04).** Dysk minikube (sterownik docker) to dysk VM
  Docker Desktop — przy 99% Loki odrzucał wszystkie pushe z Alloy komunikatem „Ingester is shutting down”, a
  wyglądał na zdrowy. Puste panele „by Pod”/dyskowe na minikube to z kolei stałe ograniczenie cAdvisora/node-exportera
  w minikube, nie błąd dashboardów (na klastrze mają dane). Szczegóły: `overlays/minikube/README.md`, „Known gaps”.
- **Trace → logi w Grafanie nie działały nigdzie (naprawione i wdrożone na klaster 2026-10-04).**
  `tracesToLogsV2` mapował `service.name` na nieistniejącą etykietę `job` i filtrował po treści linii, a `trace_id`
  jest w structured metadata. Teraz własne zapytanie `{service_name=…} | trace_id="…"` — zweryfikowane na compose i
  minikube i klastrze (logi dla wszystkich zachowanych trace'ów z requestów; health checki logów nie mają).
- **`make minikube-start` wznawia klaster na starych obrazach** — niczego nie przebudowuje. 2026-09-28 minikube
  chodził na obrazach z 2026-09-21 (sprzed fixu JVM CPU `60cdd0b`, natywnego SQL, samplingu trace'ów): dwie z pięciu
  instancji raportowały `jvm_cpu_recent_utilization_ratio` = 0, co na dashboardzie wyglądało jak "pracują 2 z 3 i 1
  z 2". Po zmianach w kodzie zawsze `make minikube-image` + `make minikube-deploy`.
- **Ruch na minikube przez `localhost:30080` rozkłada się równo** (zmierzone 2026-09-28 przy ~900rps: candidates
  290/318/288, job-offers 432/469 rps). NodePort to L4 per połączenie, ale przy takim ruchu to się uśrednia.
  Nierówny obraz obciążenia najpierw sprawdzać per-instancja RPS w Prometheusie, zanim się obwini load balancing.
  `--ports=30080:30080` istnieje, bo `kubectl port-forward` przypina cały ruch do jednego poda.
- Zmian w kodzie/konfigu appek pod ograniczenia minikube nie robimy — tylko overlay/skrypty minikube.

### containerd / Ansible
- **`failed to reserve container name` po power cyklu dotyka też zwykłych DaemonSetów, nie tylko statycznych podów
  control-plane (2026-09-23).** Po dwóch power cyklach w jeden wieczór 11 podów (`cilium-envoy` x3, `cilium-operator`,
  `kube-proxy` x3, `node-exporter` x4) utknęło w `CreateContainerError` na `worker-3`, `worker-5`, `observability-1`,
  `observability-2`. Rozpoznanie: `kubectl get pods -A -o json` + filtr po `state.waiting.reason=="CreateContainerError"`
  i wyciągnięcie ID z `reserved for "<id>"`. Fix ten sam co dla control-plane (`ctr -n k8s.io tasks kill/rm` +
  `containers delete <id>`), tu wystarczyło samo `containers delete` (kontenery były tylko zarezerwowane, bez taska —
  "task not found" jest oczekiwane). SSH: user `aarczynski` (nie `adamarczynski`!), IP z `inventory.ini`. Kubelet potrafi
  zarezerwować nowe ID przy kolejnej próbie — po czyszczeniu sprawdzić jeszcze raz. Auto-mode classifier zablokował
  pierwszą próbę (SSH + `sudo ctr ... delete`), zadziałało po ponownej, jawnej zgodzie użytkownika w rozmowie.
- **Twardy `podAntiAffinity` (1 replika appki na node) + padnięty node = zastępczy pod `Pending` bez wyjścia** — brak
  wolnego node'a, więc `app-job-offers` pracuje na 1/2 replik do powrotu node'a. Ta sama pułapka dotknęła `registry`
  (PV `local-path` przypięty do node'a, który padł). Znane i akceptowane, ale pamiętać przy diagnozie "dlaczego
  pod nie startuje".
- **Po awarii node'a w trakcie load testu Gatling potrafi żyć dalej godzinami bez wysyłania niczego realnie do klastra**
  (2026-09-23: ruch do appek zamarł o 18:36 UTC, proces Gatlinga pisał log do 20:26 UTC — 89 MB — z klientowymi
  timeoutami 60 s na Gateway; ręczny curl w tym czasie odpowiadał w 8 ms). Hipoteza (niezweryfikowana):
  `.shareConnections()` trzyma martwe połączenia. Po awarii node'a w trakcie testu zabijać test i puszczać od nowa.
- **Zdarzenia Kubernetes (`kubectl get events`) wygasają po ~1 h** — po awarii szybko zapisać, co jest potrzebne;
  potem zostają tylko logi (Loki) i Prometheus.
- **`config_path` w containerd z dwiema ścieżkami rozdzielonymi dwukropkiem cicho psuje pull przez CRI/kubelet**,
  mimo że config wygląda poprawnie w `containerd config dump`. Kubelet i tak leci po HTTPS, ignorując
  `hosts.toml`, bez żadnego logu o próbie odczytu. Fix: `config_path` jako pojedyncza ścieżka
  (`/etc/containerd/certs.d`). **`ctr images pull` jest bezużyteczne do testowania tego problemu** — nie czyta w
  ogóle ustawień CRI, daje fałszywe potwierdzenia. Testować przez realny `kubectl delete pod` + obserwację.
- Dopisanie starego inline `[registry.mirrors]`/`[registry.configs]` OBOK `config_path` zabija cały plugin CRI
  (`"mirrors" cannot be set when "config_path" is provided`) — nie mieszać obu stylów configu.
- **Po power-cyklu całego klastra static pody control-plane na masterze (`etcd`, `kube-apiserver`,
  `kube-controller-manager`, `kube-scheduler`) mogą wisieć w Headlamp/`kubectl get pods` jako
  `CreateContainerError` z `"failed to reserve container name ... is reserved for <id>"`, mimo że realne procesy
  za `<id>` **już działają** (żywy PID w `ctr -n k8s.io tasks list`, `kubectl` normalnie odpowiada). To fałszywy
  status, nie realna awaria: kubelet po restarcie gubi synchronizację z containerd i w kółko próbuje utworzyć
  nowy kontener pod tą samą nazwą/numerem próby, za każdym razem obijając się o rezerwację trzymaną przez
  kontener, który już poprawnie wystartował. **`crictl` nie jest zainstalowany na tych node'ach — używać `ctr`
  bezpośrednio** (`sudo ctr -n k8s.io containers list` / `tasks list`). Samo `systemctl restart kubelet` NIE
  rozwiązuje problemu. Fix: dla każdego z 4 ID z komunikatu błędu — `sudo ctr -n k8s.io tasks kill -s SIGKILL <id>`
  → `sudo ctr -n k8s.io tasks rm <id>` → `sudo ctr -n k8s.io containers delete <id>` — zwalnia rezerwację nazwy,
  kubelet od razu tworzy czysty kontener (parosekundowa przerwa w apiserverze, akceptowalna na single-masterowym
  klastrze bez HA). **Powtórzyło się identycznie przy KOLEJNYM power-cyklu tego samego dnia (2026-09-21,
  ~1h później)** — to nie jednorazowy fluk, trzeba to robić po każdym power-cyklu całego klastra, dopóki nie
  znajdzie się trwały fix (nieznaleziony jeszcze; podejrzenie: coś w kolejności/timingu boot-time między
  containerd a kubelet na tym sprzęcie/OS). Fix identyczny za drugim razem (nowe ID kontenerów, sama procedura).
  **Efekt uboczny do sprawdzenia przy każdym takim incydencie**: `cilium-operator` może wpaść w
  `CrashLoopBackOff` przez utratę leader election w oknie, gdy apiserver był niedostępny (`"Leader election
  lost, shutting down"` w jego logach, `dial tcp <master>:6443: connect: connection refused`) — samo się nie
  naprawia od razu przez rosnący backoff kubeleta; `kubectl delete pod` na nim (Deployment go odtworzy) jest
  szybsze niż czekanie na kolejny backoff. Sprawdzać `kubectl get pods -A | grep -v Running` całościowo po
  naprawie control-plane, nie tylko 4 static pody na masterze.

### MetalLB / Gateway / sieć
- MetalLB w trybie L2 jest **active-passive per IP** — tylko jeden node ogłasza dany adres ARP-em na raz, drugi
  node w puli nie dokłada przepustowości, tylko przejmuje przy awarii. Nie zakładać, że dodanie drugiego node'a do
  `L2Advertisement` daje load-balancing.
- Domyślne chart-owe DaemonSety (MetalLB speaker, node-exporter, itp.) mają **zaszyte na sztywno** tolerancje tylko
  dla `control-plane`/`master` — trzeba jawnie dopisywać tolerancje dla własnych taintów (`role=database`,
  `role=observability`, `role=platform`) w values, inaczej DaemonSet nie wstanie na tainted node'ach. Przy
  dodawaniu nowego taintu — pamiętać o dopisaniu tolerancji do **wszystkich** DaemonSetów (Cilium, cilium-envoy,
  Alloy, node-exporter, metallb-speaker), inaczej cicho przestają pokrywać nowy node.
- Historyczny wielotygodniowy problem "TTL exceeded co ~10 min" (spike'i HTTP, `Handler timeout` na apiserverze)
  okazał się być w warstwie fizycznej sieci Omada (switch/router/kontroler), nie w k8s — naprawiony aktualizacją
  firmware + nową anteną + pełnym restartem klastra. Jeśli podobny regularny, kilkuminutowy cykl anomalii kiedyś
  wróci: sprawdzać fizyczną sieć (ping do bramy, dowody pakietowe) RÓWNOLEGLE z warstwą k8s, nie zakładać z góry że
  to appka/Cilium/apiserver.

### Observability / Tempo / dane
- **Kafelki podów na `kubernetes-cluster-dashboard` liczą gotowość, nie fazę (poprawione 2026-11-02).** Dawniej
  „Running Pods” = `kube_pod_status_phase{phase="Running"}`: pod w CrashLoopBackOff zostaje w fazie `Running` między
  restartami, więc Grafana pokazywała „111 up”, gdy Headlamp (`containerStatuses[].ready`) pokazywał „1 down”
  (`tempo-block-builder-0`, 2026-09-22). A „Total Pods” = `count(kube_pod_info)` liczył też zakończone pody Joba
  (`hydra-clients-*`, faza `Succeeded`) — 127 vs 126. Teraz Total = pody bez `Succeeded`, Ready/Not Ready z
  `kube_pod_status_ready`, i Ready + Not Ready = Total. Nie wracać do fazy jako miary zdrowia.
- **Tempo 3.x w trybie mikroserwisowym (`tempo-distributed`) wymaga Kafki** — to twardy wymóg architektury, nie
  opcja do wyłączenia. Monolityczny single-binary chart Tempo utknął na appVersion 2.10.8 i nigdy nie dostanie
  configu pod schemat Tempo 3.x (`app.Config` przebudowany od zera) — jedyna droga do Tempo 3.x to `tempo-distributed`.
- **`storage.trace.backend: local` w `tempo-distributed` nie działa wielopodowo** — każdy pod montuje osobny
  `emptyDir`, bloki zapisane przez jeden komponent są niewidoczne dla innych. Wymaga współdzielonego backendu S3
  (RustFS, wcześniej MinIO).
- **Grafana `datasource.jsonData.timeInterval` musi zgadzać się z realnym Prometheus `scrape_interval`** — jeśli
  się rozjadą (np. `timeInterval=1s` przy `scrape_interval=1m`), `$__rate_interval` może skolabsować do okna
  mniejszego niż odstęp między próbkami i panele `rate()` pokazują "No data", mimo że surowe metryki i pipeline są
  zdrowe. Oba muszą się zmieniać razem.
- **Panele CPU z hardkodowanym oknem `rate(...[5m])` rozmywają krótkie load testy** — przy 1-2 minutowym teście
  suma/rozkład CPU na dashboardzie może wyglądać spokojnie, mimo że node jest faktycznie w 100%. Sprawdzać
  `jvm_cpu_recent_utilization_ratio` (prawie natychmiastowy) lub `kubectl top`/Headlamp zamiast ufać szerokiemu
  oknu. Wszystkie dashboardy w tym repo już używają `$__rate_interval` (self-adjusting) zamiast hardkodowanego okna
  — preferować to podejście w każdym nowym panelu.
- **Tempo query-frontend przy małym `limit` i szerokim zakresie czasu może nie doczekać się wkładu `live-store`** —
  search dzieli się na równoległe joby (backend/blocklist vs. live-store) i zwraca wynik, gdy zbierze `limit`
  trafień, nie czekając na wszystkie joby. Przy domyślnym `limit=20` w Grafana Explore świeże trace'y (<15 min)
  potrafią być niewidoczne, mimo że `live-store` ma je aktualne co do sekundy. To zachowanie Tempo 3.0.3, nie bug
  konfiguracji — obejście: podnieść pole "Limit" w Search Options do ≥100 przy sprawdzaniu świeżości trace'ów.
- **Zegary node'ów bez lokalnego NTP dają fałszywą przyczynowość w trace'ach** (dziecko-span startujący przed
  rodzicem) — `systemd-timesyncd` z domyślnym publicznym NTP ma zbyt duży jitter (13-48ms) i zbyt rzadkie
  odpytywanie (do 34 min). Fix: lokalny serwer NTP (`chrony`) na jednym z node'ów klastra dla całej podsieci —
  jitter w LAN to ułamki ms. Pułapka po drodze: `chronyd` w trybie serwera wymaga **jawnego `port 123`** w
  configu, inaczej w ogóle nie bindował gniazda serwerowego mimo że wygląda poprawnie.
- **Synchroniczny `ConsoleAppender` Logbacka pod obciążeniem potrafi (przypadkiem) działać jak rate-limiter** —
  wszystkie wątki Tomcata czekające na wspólny lock zapisu logu ograniczają realny throughput, ale też chronią
  appkę przed wyczerpaniem puli wątków przez prawdziwą pracę. Po przejściu na `AsyncAppender` ten "przypadkowy
  bezpiecznik" znika — trzeba osobno zadbać o realne zabezpieczenie (np. rozdzielić port `/actuator/health` od
  portu biznesowego, żeby liveness probe nie umierał razem z nasyconą pulą Tomcata pod realnym obciążeniem).
- **Grafana timeseries panel `lineInterpolation: "smooth"` wizualnie kasuje realną losowość danych** — spline
  interpolacja zaokrągla ostre skoki punkt-po-punkcie w gładką krzywą, więc dashboard może wyglądać "za spokojnie"
  mimo że dane w Prometheusie są poprawnie ziarniste. Znalezione 2026-09-20: 12 paneli (`basic-http-monitoring.json`,
  `jvm-monitoring.json`) miało to ustawienie, przez co losowy ruch z Gatlinga wyglądał na dashboardzie jak gładka
  obwiednia zamiast postrzępionej linii. **Fix: `"linear"` na każdym nowym timeseries panelu**, chyba że wygładzanie
  jest świadomym wyborem — dashboard obserwowalności ma pokazywać prawdziwe zachowanie systemu, nie estetykę.
- **Grafana datasource `timeInterval` jest podłogą rozdzielczości dla KAŻDEGO zapytania na tym datasource, nie
  tylko dla `rate()`/`$__rate_interval`.** To była prawdziwa (i jedyna faktycznie ważna) przyczyna "znikniętej piły"
  na panelu "Heap Memory" — nie miała nic wspólnego z Prometheus `scrape_interval`. JVM metryki (`jvm_memory_used_bytes`
  i inne) w tym projekcie idą przez agenta OTel jako **push co 1s** (`OTEL_METRIC_EXPORT_INTERVAL=1000` w
  `k8s-cluster/manifests/{candidates,job-offers}/app.yaml`) prosto do Prometheusa przez `remote_write` —
  `scrape_interval` Prometheusa (15s) ich w ogóle nie dotyczy, bo to nie jest pull. Zweryfikowane bezpośrednio:
  zapytanie do Prometheusa z `step=1` zwróciło podręcznikową piłę GC (357→416→**380** spadek→450→**347** spadek→...,
  MB), więc dane 1-sekundowe realnie tam siedziały. Mimo to panel w Grafanie renderował płaski/poszarpany zygzak,
  bo `timeInterval: "15s"` na datasource Prometheusa (ustawiony świadomie dla poprawnego `$__rate_interval` na
  panelach RPS/error — patrz wyżej) działa też jako "Min interval" dla zwykłych zapytań gauge, więc Grafana i tak
  próbkowała co 15s zamiast co 1s, gubiąc ~14 z 15 punktów na sekundę. **Fix: `"interval": "1s"` na poziomie
  panelu** (Heap Memory, Non-Heap Memory, Memory Used by Pool w `jvm-monitoring.json`) — nadpisuje floor tylko dla
  tych trzech paneli, nie rusza globalnego `timeInterval` (które musi zostać 15s dla `$__rate_interval` gdzie
  indziej). Osobno usunięte też sztywne `"min": 0` na osi Y tych samych paneli (ściskało wahanie Heap Used ~330-440MB
  do ~15% wysokości wykresu na tle Heap Max ~780MB) — to poprawka komplementarna, nie substytut fixu interwału.
  **Lekcja ogólna**: zanim zmienisz oś/interpolację żeby "odsłonić" ukryty sygnał, sprawdź surowym zapytaniem z
  małym `step` czy dane o wyższej rozdzielczości w ogóle są w Prometheusie — jeśli tak, winny jest limit
  rozdzielczości zapytania (datasource `timeInterval`/panel `interval`), nie wizualizacja.
- **Panel Loki bez cache'a przelicza całą historię od zera przy każdym odświeżeniu** — `count_over_time` po
  wszystkich serwisach na oknie 30 min potrafi skanować >1.5 mln linii/500MB (potwierdzone przez `stats.summary` w
  odpowiedzi Loki), dając 5-6s czasu ładowania nawet na spokojnym ruchu, więcej po burst teście. Fix (2026-09-20,
  `values-loki.yaml`): włączony **embedded cache** Loki (`query_range.results_cache`/`chunk_store_config.chunk_cache_config`,
  `max_size_mb: 50` każdy) — działa w tym samym procesie/podzie, bez nowej infrastruktury. **Nie mylić z chart-owym
  `resultsCache`/`chunksCache: enabled: true`** — to osobna, cięższa opcja, która deployuje dedykowany memcached
  (świadomie wyłączona w tym repo jako "extras not needed for home-lab"). Zmierzony efekt: powtórzone zapytanie na
  nakładający się zakres 6s→0.13s. Limit pamięci Loki podniesiony `1Gi→1280Mi` przy okazji, żeby zachować ten sam
  margines na burst testy co przed dodaniem cache'u.

### JVM / OTel javaagent
- **`OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap
  classpath has been appended` w logach `app-candidates`/`app-job-offers` przy starcie jest nieszkodliwy, spodziewany
  szum, nie błąd.** Standardowy efekt uboczny tego, jak działa `-javaagent:./opentelemetry-javaagent.jar` —
  agenty Javy wstrzykujące instrumentację na poziomie bootstrap classloadera używają
  `Instrumentation.appendToBootstrapClassLoaderSearch()`, co wyłącza korzyści CDS (Class Data Sharing) dla
  wszystkiego poza klasami samego boot loadera (wolniejszy start JVM o ułamki sekundy, nic więcej — nie dotyczy
  poprawności działania appki ani jakości eksportowanych metryk/traców/logów). Pojawia się na każdym starcie, na
  wszystkich środowiskach (Compose, k8s, minikube) — nie mylić z realnym problemem przy przeglądaniu logów pod
  kątem `warn`/`error` (dokładnie to zdarzyło się w tej sesji: złapane przez grep po "warn" przy skanowaniu logów
  `app-job-offers` w poszukiwaniu prawdziwej przyczyny innego problemu). Nic do zrobienia — nie próbować "naprawiać"
  przez usuwanie klas z bootstrap classpath, bo to zepsułoby samą instrumentację OTel.

### Sprzęt: płytki D0 vs C1
- **Rev 1.1 (`d04171`) to BCM2712 D0, Rev 1.0 (`d04170`) to C1** — rozpoznanie po
  `sudo strings /sys/firmware/fdt | grep -o 'bcm2712[a-z0-9]*-pinctrl'`. Na D0 **zapis** do pamięci jest ~2×
  wolniejszy od L3 w górę (memset 1,5M: 10 vs 25-34 GB/s; DRAM: 6,9 vs 13,3 GB/s), odczyt prawie równy. JVM (zerowanie
  TLAB, kopiowanie w GC) jest zapisochłonny → ~10-15% więcej CPU/request na D0. To krzem, nie kernel ani firmware
  (bootloader `2026-09-25` z "Enable background refresh on 2712d0" nic nie zmienił). Dlatego od 2026-10-03 D0 obsługują
  `master`/`observability-*`, od 2026-10-26 też `sso-1`, od 2026-10-31 `worker-6` z repliką `app-candidates`
  (zmierzone tylko ~5% drożej niż na C1); `app-job-offers` wymaga `bcm2712-stepping=c1`. Pomiary (`taskset -c 3`, `python3` + `ctypes.memset`/`memmove`, bufory 256K-64M,
  best of 3) porównywać na node'ach w tym samym stanie (pusty vs. z podem) — działająca appka zaszumia L2. Tabela
  wszystkich 12 node'ów: `k8s-cluster/RPS-SCALING.md` → "Known issue: not every Pi 5 is equally fast".
- Flash bootloadera: repo `rpi-eeprom` (paczka Ubuntu kończy się na 2024-11) i
  `sudo env PATH="$HOME/rpi-eeprom:$PATH" FIRMWARE_ROOT="$HOME/rpi-eeprom/firmware" ~/rpi-eeprom/rpi-eeprom-update -f <bin>`
  — bez `PATH` skrypt woła stary systemowy `rpi-eeprom-digest` bez `-c` i cicho nic nie przygotowuje; nowy skrypt
  flashuje od razu przez `flashrom`, restart tylko po to, żeby nowy bootloader zadziałał. SSH kluczem:
  `aarczynski@<IP z inventory.ini>`.

### Load-testing / metodologia wydajności
- **Testować jedną zmienną na raz pod realnym współbieżnym obciążeniem** — bundlowana zmiana dwóch rzeczy naraz
  potrafi zamaskować, że jedna z nich jest katastrofalna a druga to czysty zysk. Pojedynczy `EXPLAIN ANALYZE` czy request nie przewiduje zachowania pod współbieżnością.
  Więcej równoległości (większy connection pool, więcej parallel workerów Postgresa, więcej replik) nie zawsze
  pomaga, jeśli prawdziwy limit jest gdzie indziej — tylko przesuwa kolejkowanie w gorsze miejsce.
- **Jeden JVM/Postgres na fizyczny node RPi5 to wymóg poprawności, nie optymalizacja** — współdzielenie node'a
  przez dwie CPU-głodne appki dało kiedyś 87/13 split obciążenia i spiralę (throttling → wolniejsza replika →
  Envoy round-robin per-połączenie nierówno rozkłada ruch → jeszcze wolniej), kończącą się realnymi błędami przy
  RPS, który powinien być czysty.
- **Krótkie load testy** (`stepDuration=1m` wystarczy) — długie sustained testy przy wysokim RPS to właśnie to, co
  potrafi zabić node observability (nadmiar trace'ów/logów/metryk), nie sam pomiar.
- Gatling: `.shareConnections()` w `httpProtocolBuilder()` jest wymagane powyżej ~300rps — bez tego klient (Mac)
  wyczerpuje własną pulę portów efemerycznych szybciej niż zwalniają się z `TIME_WAIT`, dając fałszywe błędy po
  stronie klienta, zanim klaster w ogóle zbliży się do własnego limitu.
- **Load test tylko z generatora w VLAN 10 (Cloud), bez routera (2026-10-18).** Ruch z 192.168.0.x przez router
  ER7406 po ~4-5 min obciążenia 2100 rps staje co ~33 s na 0,3-3 s → fala ~4k × 503 z Envoya. Mac: interfejs VLAN
  `vlan0` z **MTU 1496** (przy 1500 pełne ramki z tagiem giną). Przed testem `route -n get 192.168.10.100` → `vlan0`.
- **Gatling tylko z Maca na zasilaniu (`pmset -g batt` → "AC Power") (2026-09-27).** Na baterii generator wysyła ruch
  paczkami co ~30 s i daje p99 ~900 ms przy 2000rps, co wygląda jak regresja klastra (godzina diagnozy po złej stronie).
  Rozpoznanie: równość napływu `irate(http_server_request_duration_seconds_count{job="app-candidates"}[3s])` z krokiem
  1 s — zsynchronizowany spadek i przestrzał na wszystkich replikach = klient. 90 W z monitora wystarcza.
- **Po power cyclu 2026-09-27**: unattended-upgrades podniosły kernel na `6.8.0-1065` na 9 node'ach (`worker-1`/`-4`
  zostały na 1064, `worker-2` na 6.17), a nieczyste zamknięcie wyzerowało `pg_stat_user_tables` (statystyki planera w
  `pg_class`/`pg_stats` przetrwały). Na wyniki nie wpłynęło — ale kernel dryfuje sam, warto rozważyć przypięcie.
- **`max_parallel_workers_per_gather` na `postgres-job-offers` nie ma wpływu** (2026-10-03): przy domyślnym 2
  `pg_stat_database.parallel_workers_launched` = 0 po ~6 mln transakcji — planer nie wybiera planów równoległych.
  W repo zostaje 0.
- Masowy restart całego klastra zawsze daje kilkanaście-kilkadziesiąt minut degradacji (JIT warmup appek + Cilium/
  CNI reconciliation) — nie traktować pierwszego load testu po restarcie jako miarodajnego pomiaru capacity.
