# AGENTS.md — Backend (Quarkus)

Guidance for AI agents and contributors working in `backend/`. Keep this file current when conventions change.

## Stack

- **Quarkus 3.37** (see `gradle.properties` for the platform version) on **Java 25**.
- **Gradle** with the Quarkus plugin (use the wrapper: `./gradlew`).
- **Jakarta REST** (`quarkus-rest`, the reactive/RESTEasy Reactive stack) + **Jackson** (`quarkus-rest-jackson`).
- **ArC** (`quarkus-arc`) for CDI dependency injection.
- **JUnit 5** + **REST Assured** for tests (`quarkus-junit`).
- Base package: **`at.draab`**. PostgreSQL is the target datastore; API is **hybrid GraphQL + REST**.

## Commands

Run from `backend/` (use the wrapper, not a system Gradle):

- `./gradlew quarkusDev` — **dev mode** with live reload. Preferred while developing; endpoints reload on save. Dev UI at http://localhost:8080/q/dev/.
- `./gradlew build` — compile, run tests, and produce the runnable artifact.
- `./gradlew test` — run unit/integration tests.
- `./gradlew quarkusBuild` — build the Quarkus application (`build/quarkus-app/`).
- `./gradlew build -Dquarkus.native.enabled=true` — native image (GraalVM required; slow — only when explicitly needed).

## Architecture conventions

Aim for a clean layered structure as the codebase grows (currently only `GreetingResource` scaffolding exists):

- **Resources** (`*Resource`) — JAX-RS endpoints (`@Path`, `@GET/@POST/...`). Keep them thin: validate input, delegate to a service, map to a response. No business logic or persistence here.
- **Services** — `@ApplicationScoped` CDI beans holding business logic. Injected into resources via constructor injection (preferred over field injection).
- **Repositories / persistence** — when data access is added, use Panache (`quarkus-hibernate-orm-panache`) with either the active-record or repository pattern; keep entities separate from API DTOs.
- **DTOs vs entities** — never expose JPA entities directly over the API. Map to dedicated request/response records. Use Java `record` types for immutable DTOs.
- **Transactions** — annotate service methods that write with `@Transactional`.
- **Validation** — use Jakarta Bean Validation (`@Valid`, `@NotNull`, etc.) at the resource boundary.
- **Config** — externalize everything through `src/main/resources/application.properties` and `@ConfigProperty` / config mapping interfaces. No hardcoded URLs, ports, or secrets. Use profiles (`%dev`, `%test`, `%prod`) for environment-specific values.

## Quarkus-specific guidance

- **Prefer build-time over runtime.** Quarkus does as much as possible at build time; favor CDI, `@ConfigMapping`, and extensions over reflection-heavy runtime frameworks.
- **Use official extensions** (`./gradlew addExtension --extensions="..."` or edit `build.gradle`) rather than raw Maven deps — extensions are configured for native/build-time. Keep the enforced platform BOM as the single source of versions; don't pin extension versions manually.
- **Native-friendliness matters** even in JVM mode: avoid unnecessary reflection; register classes for reflection only when required.
- **Dev Services** auto-provision containers (e.g. PostgreSQL) in dev/test — rely on them instead of hardcoding local DB config where possible.
- **Prefer imperative REST** unless a reactive (`Uni`/`Multi`) return type is genuinely needed; keep the style consistent within a resource.

## Testing

- Annotate tests with `@QuarkusTest`; use REST Assured's `given().when().get(...).then()` fluent style (see `GreetingResourceTest`).
- `*IT` integration tests under `src/native-test/` run against the packaged/native build.
- Add or update a test alongside every endpoint or behavior change; run `./gradlew test` before finishing.

## Conventions & gotchas

- Compilation passes `-parameters`; keep it (REST/CDI param name binding relies on it).
- Don't commit `build/` or `.gradle/`.
- Docker images live in `src/main/docker/` (`Dockerfile.jvm`, `Dockerfile.native`, ...).
- This project is **spec-driven** via OpenSpec (see root `AGENTS.md`). Check the relevant change under `openspec/changes/` before implementing a feature — the specs define entities (users, boards, issues, ...), roles, and API contracts.
