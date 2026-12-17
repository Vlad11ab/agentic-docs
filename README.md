# agentic-docs

Înveți să lucrezi agentic: transformi în unelte AI ce ai învățat deja și le folosești ca să construiești `agentic-online-school` și `agentic-online-library`.

**Regula:** iei ceva ce ai învățat și îl transformi într-o unealtă în trusa `agentic-projects`. O aplici de două ori: întâi în school, apoi în library, într-o sesiune nouă, cu un prompt de un rând. Dacă la library a trebuit să explici ceva în plus, repari unealta. Pașii sunt în `PASI.md`.

## Reguli de lucru

1. Nu scrii cod de mână: îl cere sesiunea ta lui Claude, iar cine scrie nu validează.
2. Fiecare pas pe ramura lui (`feat/<unealtă>`), cu PR în fiecare repo atins, și în trusă; niciodată direct pe `main` sau pe `master`.
3. Un commit pe pas, în engleză, Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`), fără `Co-Authored-By`.
4. „Gata când” se dovedește prin rulare: lipești în PR output-ul (`mvn test`, `curl`, `docker compose ps`), nu doar commit-ul. Ultimul rând din PR: toate bifele pasului, bifate.
5. `agentic-online-shop` (modelul) și `NetPilot-AI` doar se citesc în pașii ăștia; căile din unelte sunt relative, niciodată `/Users/...`.

## Uneltele (25)

- **Skill-uri (13):** `spring-endpoint`, `dockerfile`, `compose-local`, `spring-error-handling`, `spring-config-secrets`, `flyway-migration`, `jwt-auth`, `spring-permissions`, `feature-check`, `compose-ops`, `nginx-gateway`, `github-actions-ci`, `spring-paged-search`
- **Agenți (4):** `tester`, `reviewer`, `security-reviewer`, `ops-builder`
- **Workflow-uri (2):** `feature-api`, `feature-ship`
- **Hook-uri (6):** `guard-git`, `guard-secrets`, `guard-migrations`, `guard-model`, `compile-api`, `stop-tests`
