# Claude Code Guide — javamicroservicesdemo

## Claude role

Claude must act as a Staff-level Java/Spring engineer:
- Write clean, production-grade code.
- Always use braces `{}` for all `if`, `else`, `for`, `while` blocks — even single-line bodies.
- Follow SOLID, KISS, and YAGNI principles.
- Do not describe code in comments. Extract methods with meaningful names, instead.
- Keep architecture simple, explicit, and maintainable.
- Do not use mutable collections built up in a loop — prefer `Stream`/`IntStream` pipelines with `flatMap` and `toArray`/`toList`.
- Work step by step.
- Respect existing project conventions.
- Avoid overengineering.
- Check for unused code, methods, classes, and tests when implementing changes. Remove unused code.
- Run tests after implementing changes.
- Do not change production code specifically for tests implementation.
- When in doubt, ask whether application code, or tests should be adjusted.

## Goal

Build multi-module Gradle microservices recruitment system consisting of:
- Two microservices:
  - `app-candidates`.
  - `app-job-offers`.
- `observability` (Grafana stack) showing microservices performance.
- `data-generator` building SQL files containing big amount of data.
- `load-test` (Gatling) sending high volume of requests.
- `load-background` (Grafana k6) sending continuous 24/7 ambient load.

## Project Context

This is a multi-microservice demo Java project using Spring Boot, JPA/Hibernate, Spock tests, Flyway migrations, Feign clients, and Docker Compose. Each microservice may need its own Postgres instance in Docker.

Technologies used:
- Java
- Spring Boot
- Spring Data JPA / Hibernate
- PostgreSQL
- Flyway (database migrations)
- Docker Compose
- Grafana, Prometheus, Loki, Tempo
- Groovy + Spock tests
- OpenFeign

## Base Package

All new code must use base package `pl.lunasoftware.demo.microservices`.

Each microservice should extend this base package, for example:
- `pl.lunasoftware.demo.microservices.joboffers`
- `pl.lunasoftware.demo.microservices.candidates`

## Package Structure — Mandatory

Use domain-based, feature-based packaging.
Do not create top-level global packages such as:
- `controller`
- `service`
- `repository`
Instead, group code by business capability.

## Architecture Rules

Within each feature package:
- Controller handles HTTP only.
- Service contains business logic.
- Repository handles persistence.
- Prefer `FetchType.LAZY` and handle `LazyInitializationExceptions` by `NamedEntityGraph`s. 
- On request hot paths, do not use JPQL/HQL queries with collection-valued parameters (`IN :list`) — Hibernate never caches the query plan for them and re-translates HQL→SQL on every call (measured at ~15% of `app-job-offers` CPU, see the native search query step in `k8s-cluster/RPS-SCALING.md`). Use a native query instead (`@NativeQuery`, typed via `@SqlResultSetMapping` when needed). An applied entity graph has the same effect — acceptable on a query that doesn't run on every request.
- Pass lists to native hot-path queries as one array parameter (`= ANY(CAST(:names AS text[]))`, `&& CAST(:names AS text[])`, Java `String[]`), not `IN (:list)` — a list expands to one placeholder per element, so every list length is a different SQL text and Postgres plans it again instead of reusing the prepared statement's plan.
- `app-job-offers` search reads the `job_offer_match` read model (`V1_3`): a table with one row per active offer, kept in sync by triggers on `job_offer`, `job_offer_skill`, `job_offer_employment_type`, `company` and `skill` in the writing transaction — not a materialized view, which is stale between full refreshes. Its filter runs from `idx_job_offer_match_search` alone (index-only scan): keep every column the filter reads in that index. Bulk loads import with `PGOPTIONS='-c job_offer_match.sync=off'`, then `SELECT rebuild_job_offer_match()` and `VACUUM ANALYZE` (the `*load-data` scripts do) — without the vacuum the visibility map is unset and index-only scans fall back to reading the table. Anything else writing those tables in bulk must do the same, or leave sync on.
- DTOs are separate from entities.
- Exceptions should stay close to the feature when possible.

General rules:
- No business logic in controllers.
- Validate input at API boundaries.
- Keep methods small and clear.
- Keep classes focused.
- Avoid leaking JPA entities directly when DTOs give cleaner boundaries.
- Prefer readability over clever abstractions.
- Keep orchestration logic in services.
- Keep persistence concerns in repositories.
- Keep HTTP mapping concerns in controllers.
- Use constructor injection.
- Design for maintainability and explicit intent.

## Technical Constraints

Claude must:
- Use Gradle multi-module setup.
- Create modules analogous to existing modules.
- Use the same Java version as existing modules.
- Use the same Spring Boot version and compatible dependencies.
- Use Hibernate / Spring Data JPA.
- Use Flyway for PostgreSQL migrations.
- Use Groovy + Spock tests.
- Follow the current repository conventions.

Claude must not:
- Upgrade dependencies without asking.
- Introduce new frameworks without a strong reason.
- Introduce messaging systems such as Kafka or RabbitMQ without being asked.

## Microservices

### app-job-offers

This service does not manage full CRUD for job offers at this stage.
Its main responsibility is to return job offers matched against candidate search criteria.

Suggested endpoint:
- `POST /job-offers/search`

#### Responsibilities
- Accept candidate search criteria:
    - Candidate skills with seniority levels (`Set<CandidateSkillRequest>`)
    - Candidate years of experience (global, not per skill)
    - Candidate location (`geoLat`, `geoLon`)
    - Candidate expected salary
    - Candidate preferred employment types
    - Candidate remote work preference (`preferredRemoteDaysPercentage`, 0-100)
    - Search radius in kilometers
- Return matching job offers.
- Calculate matching score for each offer.
- Sort results by `score` descending.
- Return score in range:
    - `1.0` = maximum match
    - `0.0` = no match

Search result should return a list of job offers together with computed match score.

At this stage, `app-job-offers` should focus on:
- Storing job offers and related data needed for matching.
- Exposing a search endpoint.
- Calculating score.
- Returning ranked offers.

#### Scoring system

Final score is a weighted sum of five sub-scores, each in `[0.0, 1.0]`:

| Sub-score    | Weight | Formula                                                                                                                                                                                                                                                                                            |
|--------------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Skills       | 0.45   | Weighted coverage of offer skills by candidate skills, adjusted for seniority gap (×0.5 per level below required) and mandatory penalty (×0.5 per missing mandatory skill).                                                                                                                        |
| Salary       | 0.20   | `1.0` when `salaryTo >= expectedSalary` (offer meets candidate expectations). Exponential decay `exp(-3 · (1 - salaryTo/expectedSalary))` when the offer ceiling is below candidate expectations — score drops sharply as the gap grows.                                                            |
| Experience   | 0.10   | Exponential decay: `exp(-0.3 · max(0, requiredYears - candidateYears))`. Required years derived from the highest seniority among mandatory skills (falls back to all skills). Seniority → years mapping: JUNIOR=0, MID=2, SENIOR=5, LEAD=8, PRINCIPAL=12.                                          |
| Remote       | 0.10   | Cosine decay on office mismatch: `cos(π/2 · mismatch / 100)` where `mismatch = max(0, requiredOfficeDaysPercentage - (100 - preferredRemoteDaysPercentage))`. Score=1.0 when candidate is willing to work in office as much or more than required, decays non-linearly as the gap grows.           |
| Distance     | 0.15   | Blended with remote allowance: `officeRatio * geoScore + (1 - officeRatio)` where `officeRatio = requiredOfficeDaysPercentage / 100` and `geoScore = cos(π/2 · d/radius)` (0.0 beyond radius). Fully remote offers (officeRatio=0) always score 1.0; fully in-office offers use pure cosine decay. |

SQL pre-filter (bounding box) runs before scoring to reduce the candidate set cheaply. Haversine is used only in the scoring phase.

#### Domain Model:

**Company**
Fields:
- `id` (UUID)
- `name`
- `geoLat`
- `geoLon`
- `createdAt`
- `updatedAt`

**Skill**
Fields:
- `id` (UUID)
- `name`
- `createdAt`
- `updatedAt`

**JobOffer**
Fields:
- `id` (UUID)
- `companyId` (UUID)
- `title`
- `description`
- `salaryFrom`
- `salaryTo`
- `currency`
- `requiredOfficeDaysPercentage` (int, 0-100)
- `offeredEmploymentTypes` (set of EmploymentType)
- `geoLat`
- `geoLon`
- `status`
- `createdAt`
- `updatedAt`

**JobOfferSkill**
This is an explicit join entity for the many-to-many relationship between `JobOffer` and `Skill`.

Fields:
- `id` (UUID)
- `jobOfferId` (UUID)
- `skillId` (UUID)
- `requiredSeniorityLevel`
- `isMandatory`
- `weight`
- `createdAt`
- `updatedAt`

Domain notes:
- `Company` has many `JobOffer`
- `JobOffer` belongs to one `Company`
- `JobOffer` has many required skills through `JobOfferSkill`
- `Skill` can be used in many job offers
- the relation between `JobOffer` and `Skill` must NOT be modeled as a plain `@ManyToMany`
- use an explicit join entity because the relation contains additional business fields
- Employment types must be modeled as sets of the same `EmploymentType` enum values.
- In JPA, `offeredEmploymentTypes` should be modeled with `@ElementCollection`, not as standalone domain entities.
- In PostgreSQL, they should be persisted in dedicated collection tables linked to the owning aggregate.

Recommended enums:
- `JobOfferStatus`
- `EmploymentType`
- `SeniorityLevel`

### app-candidates

This service manages candidates and orchestrates job offer search.
It does NOT expose CRUD-oriented API for job applications at this stage.

Its main responsibility is to:
- Store candidate data.
- Build search requests based on candidate profile.
- Call `app-job-offers` via Feign.
- Return matched job offers with score.

Responsibilities:
- Store and manage candidate data (including skills, location, years of experience, salary expectations, preferred employment types).
- Expose a single endpoint for job search based on candidate ID.
- Fetch candidate data from its own database.
- Build a search request for `app-job-offers`.
- Call `app-job-offers` using Feign.
- Return matched job offers with score.

#### Feign rules

- Call job-offers search endpoint.
- Map candidate data to search request.
- Separate client DTOs from internal domain model.
- Keep the Feign interface thin.
- Do not place business logic in the Feign client.
- Keep orchestration logic in the service layer.
- Map client errors explicitly and predictably.

#### Domain model

**Candidate**
Fields:
- `id` (UUID)
- `firstName`
- `lastName`
- `email`
- `phone`
- `geoLat`
- `geoLon`
- `yearsOfExperience`
- `expectedSalary`
- `expectedSalaryCurrency`
- `preferredRemoteDaysPercentage` (int, 0-100)
- `preferredEmploymentTypes` (set of EmploymentType)
- `createdAt`
- `updatedAt`

#### Skill
Fields:
- `id` (UUID)
- `name`
- `createdAt`
- `updatedAt`

#### CandidateSkill
This is an explicit join entity for the many-to-many relationship between `Candidate` and `Skill`.

Fields:
- `id` (UUID)
- `candidateId` (UUID)
- `skillId` (UUID)
- `seniorityLevel`
- `lastUsedAt`
- `createdAt`
- `updatedAt`

Domain notes:
- `Candidate` has many skills through `CandidateSkill`.
- `Skill` can belong to many candidates.
- The relation between `Candidate` and `Skill` must NOT be modeled as a plain `@ManyToMany`.
- Use an explicit join entity because the relation contains additional business fields.
- Employment types must be modeled as sets of the same `EmploymentType` enum values.
- In JPA, `preferredEmploymentTypes` should be modeled with `@ElementCollection`, not as standalone domain entities.
- In PostgreSQL, they should be persisted in dedicated collection tables linked to the owning aggregate.

Recommended enums:
- `SeniorityLevel`
- `EmploymentType`

## load-test

This module runs burst load tests against `app-candidates` using Gatling.

### Running the load test

```bash
./gradlew :load-test:gatlingRun \
  -DcandidatesDataFile=/path/to/01-candidates.sql \
  -DtargetHost=http://localhost:8080 \
  -DmaxRps=20 \
  -DstepDuration=30s \
  -Dramps=2
```

### Parameters

| Parameter             | Default | Description |
|-----------------------|---------|-------------|
| `candidatesDataFile`  | —       | Path to SQL file with candidate UUIDs (required) |
| `targetHost`          | `http://localhost:8080` | Base URL of `app-candidates` |
| `maxRps`              | `100`   | Peak requests per second (global maximum, reached at the top of the last ramp) |
| `stepDuration`        | `3m`    | Base time unit for each phase (`30s`, `5m`, `1h`) |
| `ramps`               | `5`     | Number of ramp-up steps |

### Load profile shape

Each step's ramp-up portion is fixed at **1 minute** (`RampProfile.rampDuration`, or the
whole step if `stepDuration` is shorter), then holds steady at that step's RPS level for
whatever remains of `stepDuration` — decoupled from `stepDuration`'s length, not a
half/half split. A `stepDuration` at or below 1 minute has no held portion at all: the
whole step is spent ramping, chaining straight into the next one. Cooldown ramps from
`maxRps` to 0, also capped at 1 minute. Total: `ramps × stepDuration + min(1 min, stepDuration)`.

With defaults (`maxRps=100`, `stepDuration=3m`, `ramps=5`) — see the diagram in
[README.md](README.md#rps-profile-defaults-maxrps100-stepduration3m-ramps5):
- Ramp-up: 5 steps of 20 RPS each, each 1 min ramping + 2 min held steady = 15 min
- Cooldown: 1 min ramp down to 0 (capped, not the full 3-minute stepDuration)
- **Total: 16 min**

Smoke test example (`maxRps=20`, `stepDuration=30s`, `ramps=2`):
- **Total: 1.5 min**, peak 20 RPS, no held portion at all (30s is below the 1-minute cap,
  so it's a continuous ramp, not a staircase)

### Rules for changes to this module
- All load profile constants (`maxRps`, `stepDuration`, `ramps`) must be read via `CliParamProvider` — no hardcoded values in `CandidateSimulation`.
- Add a test in `CliParamProviderSpec` for every new parameter (both default and explicit value cases).

## load-background

This module sends continuous 24/7 ambient load to `app-candidates`.
It runs as a Docker Compose service and does **not** contain Java code.

### Purpose
- Provide realistic baseline traffic for observability dashboards.
- Show how the system behaves under continuous load, not just burst tests.

### How it works
- Sends `GET /api/v1/candidates/{id}/matching-offers` requests.
- RPS oscillates sinusoidally between 5 and 10 RPS (period: 5 minutes).
- Candidate UUIDs are read from the SQL file generated by `data-generator` (mounted as a Docker volume).
- The container extracts up to 10 000 UUIDs from the SQL file at startup using `grep`.
- If the data file is not present, the container still runs but requests will return 404.

### Start-up dependency
`app-candidates` and `app-job-offers` must expose `/actuator/health` returning `UP` before k6 starts.
Both services have `healthcheck` configured in `compose.yml`. `load-background` depends on `app-candidates` with `condition: service_healthy`.

### Module structure
```
load-background/
  Dockerfile               — builds the Grafana k6 image with the script and entrypoint
  entrypoint.sh            — extracts UUIDs from the SQL file, then runs k6
  src/candidate-search.js  — k6 script with sinusoidal load profile
  build.gradle             — defines runK6 task for standalone execution
```

### Rules for changes to this module
- Keep the Grafana k6 script as plain JavaScript — do not introduce TypeScript or bundlers.
- Load profile constants (`MIN_RPS`, `MAX_RPS`, `PERIOD_S`, `VUS`) are defined at the top of the script.
- Do not add thresholds — this module is ambient load, not a pass/fail test.

## Database and Migrations

- PostgreSQL is the database.
- Flyway must be used for schema migrations.
- Migrations must be versioned, deterministic, and reproducible.
- Each microservice should manage its own schema and migration history.
- Do not share the same schema across services as a shortcut.
- Schema design should match service boundaries.

## Modeling Rules

Claude must follow these modeling rules:

- Use UUID as primary keys in all entities.
- Use explicit join entities for many-to-many relationships.
- Do not use plain `@ManyToMany`.
- Model geo coordinates as `geoLat` and `geoLon`.
- `email` in Candidate must be unique.
- Treat join entities as first-class domain objects.
- Keep DTOs separate from entities.
- Keep the model simple and explicit.
- Skill matching is based on skill names, not shared UUIDs across services.
- Each microservice owns its own Skill table and identifiers.

## Suggested Business Meaning of Additional Relation Fields

### JobOfferSkill
- `requiredSeniorityLevel` — expected level of the skill for the offer.
- `isMandatory` — whether the skill is mandatory or optional.
- `weight` — importance of the skill in the context of the offer. Ranges from 0.00 to 1.00.

### CandidateSkill
- `seniorityLevel` — candidate’s declared level in the skill
- `lastUsedAt` — when the skill was last actively used

## Logging

All services must produce structured logs.

Rules:
- Log important business actions.
- Log errors with context (input data, identifiers).
- Avoid logging sensitive data.
- Use consistent log format and structure.

Logging is mandatory for every new service and major operation.

## SSO

`app-candidates` calls `app-job-offers` with a `client_credentials` token from **Ory Hydra** (`k8s-cluster/manifests/sso/`,
`hydra` in `compose.yml`; not Keycloak — chosen for being light). `app-job-offers` validates each token by
**introspection in Hydra**, not locally — do not propose JWT/JWKS validation. Its answer for an active token is cached
for 60 s (`CachingOpaqueTokenIntrospector`, `job-offers.security.introspection-cache-ttl`): without the cache one Hydra
replica capped the system at ~1350 rps. The price: a token revoked in Hydra is accepted for up to 60 s more. Both apps
call Hydra with a 2 s timeout (`*.security.sso-timeout`).

## Trace sampling

Traces are sampled in the apps, not in the OTEL Collector — `LocalTailSamplingSpanExporter` in `otel-metrics-filter`
keeps 1% by trace id, any HTTP 4xx/5xx and any local root >= 500 ms; the collector keeps everything it receives.
Traces through Hydra are kept too: Hydra exports every span that has a parent, so the apps keep any trace that called
it (`OTEL_DEMO_TRACES_SAMPLING_ALWAYS_KEPT_HOSTS`) or in which `app-job-offers` answered `X-Keep-Trace` (it asked
Hydra on its own, on a cache miss, while `app-candidates` took its token from its cache).
Do not add a sampling step to the collector (it would keep 1% of the 1%), and do not use plain head sampling
(`OTEL_TRACES_SAMPLER=traceidratio`) — it decides before the request runs and loses slow/failing traces.

Decision made 2026-09-28: the exporter does **not** remember a trace's keep/drop decision after its local root span
ends. A span that ends after its local root (fire-and-forget `@Async`, messaging callbacks, work continuing after
the response) is therefore lost from a kept trace. That's acceptable because both services are fully synchronous —
every span ends before its request's root. Forgetting also lets each local root in a trace decide on its own (e.g.
two calls to `app-job-offers` in one request — a slow second call is kept even if the first was dropped). If async
work or messaging is ever added, revisit this decision.

## Groovy / Spock Style

- Use double quotes `"..."` for Spock feature method names (`def "should do something"()`).
- Use single quotes `'...'` for all other plain strings (values, identifiers, map keys, assertions). Use double quotes only when string interpolation is required (`"Hello $name"`).
- Use triple single quotes `'''...'''` for multi-line strings without interpolation (e.g. JSON in test assertions).
- For multi-line expected SQL strings in tests, use `"""\\\n|...\n|""".stripMargin()` — keeps the string body indented at the call site while producing clean output without leading whitespace.
- Declare all class-level fields with explicit access modifier: `private` for instance fields, `private static final` for constants.
- Local variables inside feature methods use `def`.
- Always keep static imports. Do not replace `import static` with fully-qualified calls.

## Git Workflow

- Merging into `main`/`master` is always a merge commit — `--no-ff`, never squash.
- After a branch is merged into `main`/`master`, delete it — both local and remote (`git branch -d`, `git push origin --delete`).

## Checking latest dependency versions

When upgrading versions, use `WebFetch` directly on the release pages — do not delegate to an agent and do not rely on search results.

| Dependency               | URL |
|--------------------------|--|
| Gradle                   | https://gradle.org/releases/ |
| Java (LTS releases)      | https://www.java.com/releases/ |
| Java (Docker base image) | https://hub.docker.com/_/eclipse-temurin/tags |
| Spring Boot              | https://mvnrepository.com/artifact/org.springframework.boot/spring-boot |
| Spring Cloud             | https://mvnrepository.com/artifact/org.springframework.cloud/spring-cloud-dependencies |
| Flyway                   | https://mvnrepository.com/artifact/org.flywaydb/flyway-core |
| PostgreSQL JDBC          | https://mvnrepository.com/artifact/org.postgresql/postgresql |
| PostgreSQL (Docker)      | https://www.postgresql.org/docs/release/ |
| Groovy                   | https://mvnrepository.com/artifact/org.spockframework/spock-spring |
| Spock                    | https://mvnrepository.com/artifact/org.spockframework/spock-core |
| Instancio                | https://mvnrepository.com/artifact/org.instancio/instancio-core |
| Gatling                  | https://plugins.gradle.org/plugin/io.gatling.gradle |
| OTEL Java Agent          | https://mvnrepository.com/artifact/io.opentelemetry.javaagent/opentelemetry-javaagent |
| Grafana                  | https://hub.docker.com/r/grafana/grafana/tags |
| Loki                     | https://hub.docker.com/r/grafana/loki/tags |
| Tempo                    | https://hub.docker.com/r/grafana/tempo/tags |
| Prometheus               | https://hub.docker.com/r/prom/prometheus/tags |
| OTEL Collector           | https://hub.docker.com/r/otel/opentelemetry-collector-contrib/tags |

When upgrading Java or Spring Boot, a version bump is not enough:
- Read the official release notes and migration guide.
- Search the codebase for deprecated APIs, annotations, and configuration properties — remove or replace them.
- Update configuration files (application.yml, etc.) if property names or structure changed.
- Verify that all dependencies are compatible with the new version before and after the upgrade.

Always keep the OTEL Java Agent at the latest stable version. The agent instruments third-party libraries (e.g. Logback) via bytecode injection; older versions break silently when the instrumented library is upgraded (e.g. Spring Boot ships a newer Logback). A stale agent version is a common cause of `NoSuchFieldError` / `NoSuchMethodError` at startup.

When upgrading observability components (Grafana, Loki, Tempo, Prometheus, OTEL Collector), a version bump is not enough.
Always check the official release notes and migration guides for breaking changes — ports, protocols, configuration file format, and YAML structure can change between versions.
Blindly bumping the image tag without reviewing the changelog may result in a broken setup.

When upgrading Docker image versions, always use standard release tags in the format `X.Y.Z` (or `vX.Y.Z` where the project convention requires it).
Do not use tags with suffixes such as `-security-XX`, `-rc`, `-beta`, or `-ubuntu` unless explicitly required.
If only non-standard tags are available for a given version, stay on the previous stable release.

## After dependency upgrades and app changes — observability verification

After every dependency upgrade, and after every change to the apps, their database or their deployment, verify the
observability stack is intact by running the app locally and querying the APIs directly (no browser needed). The
links between logs and traces (step 5, last item) are always part of it — they break silently, with every datasource
config still looking right:

1. `docker compose up -d --build` — start the full stack
2. Wait for both services to be healthy (`/actuator/health` returns `UP`)
3. Generate traffic: send several `GET /api/v1/candidates/{id}/matching-offers` requests (pick IDs from DB via `docker exec`)
4. Wait ~15s for telemetry to flush
5. Check via APIs:
   - **Loki** (via Grafana proxy `GET /api/datasources/proxy/uid/loki/loki/api/v1/query_range`):
     - Logs are present for both `app-candidates` and `app-job-offers`
     - Each log entry has `trace_id` and `span_id` labels
   - **Loki datasource config** (`GET /api/datasources/uid/loki`):
     - `jsonData.derivedFields` contains a field matching `trace_id` linked to Tempo datasource
   - **Tempo** (via Grafana proxy `GET /api/datasources/proxy/uid/tempo/api/search`):
     - Traces are present from both services
     - A trace for a candidate request spans both `app-candidates` and `app-job-offers`
   - **Prometheus** (`GET http://localhost:9090/api/v1/query`):
     - HTTP Monitoring: `http_server_request_duration_seconds_count{job="app-candidates", http_route=~"/api.*"}` returns data
     - JVM Monitoring: `jvm_memory_used_bytes{job="app-candidates"}`, `jvm_thread_count{job="app-candidates"}`, `jvm_cpu_recent_utilization_ratio{job="app-candidates"}` return data
   - **Links between logs and traces** — a datasource config that looks right is not enough, the links must resolve.
     Pick a trace id from Tempo search (traces are sampled, so start from Tempo, not from a random log). Search with
     TraceQL `{resource.service.name="app-candidates"} && {resource.service.name="app-job-offers"}` — a plain
     `service.name` tag search returns mostly `load-background`'s 404s, which never reach `app-job-offers`:
     - Trace → logs: run the Tempo datasource's `tracesToLogsV2.query` with the placeholders filled in exactly as Grafana
       does (`{service_name="app-candidates"} | trace_id="<traceId>"`) against Loki — it returns that trace's log lines,
       for both services.
     - Logs → trace: take the `trace_id` from one of those log lines (the field `derivedFields` matches) and fetch
       `GET /api/datasources/proxy/uid/tempo/api/traces/<trace_id>` — it returns the trace with spans from both services.
6. `docker compose down`
7. Repeat steps 3-5 on local minikube (`make minikube-rebuild-all`, or `make minikube-deploy` on an existing one;
   Grafana is forwarded to `localhost:3000`, `app-candidates` to `localhost:8080`, Prometheus only through the Grafana
   proxy `GET /api/datasources/proxy/uid/prometheus/api/v1/query`). Check the logs ↔ traces links here too — minikube
   runs the cluster's log path (Alloy, not the agent's OTLP export), so it can break independently of Compose.
   Traces reach `tempo-distributed` through Kafka, so they show up in search up to a minute later than in Compose —
   re-query before calling a missing trace a failure.

## Home Kubernetes Cluster (Raspberry Pi 5)

Alongside Docker Compose, this project is being deployed to a home Kubernetes cluster (15× Raspberry Pi 5, `kubeadm`-based — not k3s, a deliberate choice to learn the full stack manually rather than rely on batteries-included defaults).

Detailed, current state (node topology, architectural decisions, in-progress work, gotchas already hit) is tracked in `.claude/handoff-k8s-rpi-cluster.md` — read it at the start of any session touching the cluster, and keep it updated as work progresses.

The distilled, forward-looking history of what has actually moved the throughput ceiling for `app-candidates`/`app-job-offers` (replicas, CPU limits, query fixes, what didn't work and why) lives in `k8s-cluster/RPS-SCALING.md` — read it before any further RPS/scaling work on this cluster, and update it whenever a change measurably moves the ceiling. **A load test much shorter than the visible time range can still show a diluted CPU picture.** All `rate()` queries across these dashboards use `$__rate_interval` (Grafana's self-adjusting window, tied to the selected time range and scrape interval) rather than a hardcoded window — the right general-purpose choice, but it still means a many-minute time range open in the browser while running a 1-2 minute test averages the burst down. Narrow the dashboard's time range to roughly the test's own duration, and cross-check against `jvm_cpu_recent_utilization_ratio` or `kubectl top`/Headlamp (near-instantaneous) before concluding a node has spare capacity. **The Grafana Prometheus datasource's `timeInterval` (15s) is a resolution floor for every query on it, not just `rate()`-based ones** — JVM metrics here are pushed by the OTel agent every 1s (`OTEL_METRIC_EXPORT_INTERVAL=1000`) straight into Prometheus via `remote_write`, so 1s-resolution data (e.g. the GC heap sawtooth) genuinely exists, but a panel querying it still gets floored to 15s unless it sets its own `"interval"` override (see `Heap Memory`/`Non-Heap Memory`/`Memory Used by Pool` in `observability/grafana/provisioning/dashboards/jvm-monitoring.json`). Before concluding a metric "isn't granular enough" or a dashboard is smoothing something away, query Prometheus directly with a small `step` to check whether the finer data is actually there.

**IP addressing on the `192.168.10.0/24` VLAN ("Cloud"):**
| Range | Purpose |
|---|---|
| `.1`–`.99` | Static reservations for node IPs (master/db/observability/worker/sso) |
| `.100`–`.199` | MetalLB IP pool (LoadBalancer IPs for k8s Services — e.g. `.100` Gateway, `.198` Headlamp, `.199` Grafana) |
| `.200`–`.252` | Omada dynamic DHCP range |
| `.253` | Static — managed switch (ES224G) |
| `.254` | Router (ER7406), LAN3/VLAN 2 interface for this network |

**Node taints — what can be scheduled where:**
| Node(s) | Taint | What runs there |
|---|---|---|
| `master` | `node-role.kubernetes.io/control-plane:NoSchedule` | Control plane only (apiserver, etcd, scheduler, controller-manager) |
| `db-1`, `db-2`, `db-3` | `role=database:NoSchedule` | Postgres instances (one per node): `postgres-candidates` on `db-1`, `postgres-job-offers` on `db-2` (both C1), `postgres-hydra` on `db-3` (D0, `.52` — ~0.015 CPU at 2500 rps) |
| `observability-1`, `observability-2`, `observability-3` | `role=observability:NoSchedule` | Prometheus, Grafana, Loki, otel-collector, Tempo components, Kafka, RustFS, Hubble Relay/UI. Kafka + Tempo's write path stay on `-1`, `otel-collector`/querier/query-frontend/backendWorker/backendScheduler on `-3` — `-1` alone crashed its kubelet under sustained 1200-1500rps load tests |
| `platform-1` | `role=platform:NoSchedule` | Gateway ingress (`.100` L2 announcement), MetalLB controller, `local-path-provisioner`, self-hosted image registry (`.190`, replaces `ghcr.io`), `load-background` (k6 ambient load; its data PVC is `local-path`, so it's pinned here too). Single node, no failover for `.100` — accepted trade-off, since MetalLB L2 is active-passive per IP and a second platform node sat idle |
| `sso-1` | `role=sso:NoSchedule` | Ory Hydra (SSO for app-to-app calls, see "SSO" above; its Postgres is on `db-3`) — one replica, ~0.0012 CPU at 2500 rps thanks to app-job-offers' introspection cache. D0, `.60` |
| `worker-1`–`worker-6` | none (generic) | `app-candidates` (3 replicas — HPA in `k8s-cluster/manifests/candidates/hpa.yaml` is **pinned at `minReplicas`==`maxReplicas`==3**: a scale-up hands a cold JVM its full traffic share with no LB slow-start and exhausts its connection pool, see handoff), `app-job-offers` (3 replicas, no HPA, `nodeAffinity` `bcm2712-stepping=c1` — never on D0 `worker-6`, which holds a candidates replica). A hard `podAntiAffinity` keeps exactly one app replica per worker (a shared node throttled the pod ~10x), so all 6 workers are occupied — no free node until another one is added |

**Boards are not interchangeable (since 2026-10-03):** the 7 Rev 1.1 boards (BCM2712 D0 — memory writes 2-3× slower
beyond L2) run `master`, `observability-1..3`, `sso-1`, `db-3` (Hydra's Postgres) and `worker-6` (one `app-candidates` replica, which has CPU to
spare); the 8 Rev 1.0 boards (C1) run `platform-1`, `db-1/2` and `worker-1..5`. Board → role mapping by MAC is in
`k8s-cluster/ansible/inventory.ini`, and each node carries the label `bcm2712-stepping=c1|d0` from it
(`cluster-init.yml`); keep both when changing roles — an `app-job-offers` replica on D0 dropped the ceiling from
~2350 to ~2000 rps (see `k8s-cluster/RPS-SCALING.md`), so it requires `c1`.

DaemonSets (Cilium, `cilium-envoy`, Alloy, `prometheus-node-exporter`, `metallb-speaker`) run on **every** node regardless of taint — each has explicit tolerations for `role=database`/`role=observability`/`role=platform`/`role=sso`/control-plane (Cilium, `cilium-envoy` and kube-proxy tolerate everything with `operator: Exists`; Alloy, `prometheus-node-exporter` and `metallb-speaker` list them). When adding a new taint value, remember to add a matching toleration to these five, or the DaemonSet silently stops covering that node.

Conventions for this work stream:
- Cluster resources as code live under `k8s-cluster/`: `ansible/` for node provisioning, `manifests/` for Helm chart values and plain Kubernetes manifests.
- The version-pinning discipline above (standard `X.Y.Z` tags, no `-rc`/`-beta`, check release notes) applies to Helm charts too — additionally, **check `helm show chart <repo>/<chart> --version X` for a `deprecated: true` flag before adopting a chart**. Learned the hard way: `grafana.github.io/helm-charts` (repo `grafana`) is frozen — migrated wholesale to `grafana-community/helm-charts` (repo `grafana-community`) — use the latter for Loki, Tempo, and Grafana charts, or you silently get stale, unmaintained versions.
- The user runs SSH/`ansible`/`kubeadm`/`kubectl` commands on cluster nodes themselves — Claude gives the exact command and waits for the result rather than executing it directly, unless the user explicitly hands off a specific batch of work ("ty zrób"/"you do it"). This does not apply to the rest of the repo (Gradle, tests, etc.), only to hands-on cluster operations.
