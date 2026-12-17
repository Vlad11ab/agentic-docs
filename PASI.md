# Pașii

Iei ce ai învățat (Spring Boot, JPA, Flyway, securitate cu JWT, teste Mockito, Docker, compose, nginx, GitHub Actions) și îl transformi în unelte AI în trusă (`agentic-projects`). Fiecare unealtă o scoți din exemplul cel mai bun: `agentic-online-shop` (modelul) sau codul tău (`NetPilot-AI`, lecțiile). Nu scrii cod de mână: i-l ceri lui Claude.

Fiecare pas are trei părți. **Scoate** creează sau repară unealta în trusă. **Aplicarea 1** o folosește în `agentic-online-school`. **Aplicarea 2** o folosește în `agentic-online-library`, într-o sesiune nouă, doar cu promptul de un rând. Bifele sunt „Gata când”; output-ul îl lipești în PR. Bifezi o aplicare doar dacă diff-ul ei nu e gol. Dacă la Aplicarea 2 a trebuit să-i explici ceva în plus, repari unealta și reiei Aplicarea 2. Unealta ia convențiile proiectului (pachetul pe feature, `Clock`, porturile) din `CLAUDE.md` și docs-urile lui, nu le scrie în ea. Ordinea feature-urilor: F1 → F3a → O → CI → F2 → F3b → F4 (library n-are F3b: e inclus în F3a).

Lucrezi pe Mac, în zsh, din `~/Documents/agentic-projects` (Claude pornește de aici, deci hook-urile trusei merg în toate proiectele). `mvn`, nu `./mvnw`. Docker Desktop pornit înainte de pașii cu compose. Fiecare pas pornește din `master` / `main` actualizat: în trusă pe `feat/<unealtă>`, în proiect pe ramura feature-ului (de ex. `feat/f3a-auth`).

Local: după pasul 3, MySQL din `*-api/docker-compose.yaml` (`docker compose up -d --wait`), apoi `export DB_PASSWORD=school` (library: `library`) și `mvn spring-boot:run` într-un terminal separat (Ctrl+C îl oprește). Stiva fără IDE: `docker compose up -d --build --wait` în `*-client`. Pe server: doar `*-ops/docker-compose.yaml`. Testele: `mvn test` (unit cu Mockito și MockMvc standalone). `$API`, `code`, `H`, `token`, `reg` vin din „setup comun” din `FEATURES.md`.

Sursele: modelul cu `git -C agentic-online-shop show <sha>`. NetPilot cu `git -C NetPilot-AI show <sha>`: commit-urile stau pe ramura `feat/implement-f1`; review-ul `cc324cc` e un PDF pe `main`, îl deschizi din checkout. Trusa cu `git show <sha>`: `5d11355` pe `master`, `95fd40f` pe `feat/guards`, `7a1aba9` și `e38e3d3` pe `trusa/spring-endpoint`. Lecțiile, în repo-urile lor: `spring-db` și `shopy-api` (GitHub `Vlad11ab`), `flyway-starter` și `nginx-starter` (ramura `main`).

**Înainte de pasul 2, o dată:**
- [ ] `agentic-online-shop`, `agentic-online-school` și `agentic-online-library` sunt clonate în `~/Documents/agentic-projects/`, lângă `.claude/` (hook-urile le caută acolo);
- [ ] PR-uri pentru ce ai pe 16 dec.: în trusă `chore/start`, apoi `feat/guards`, apoi `trusa/spring-endpoint`, toate spre `master`, îmbinate în ordine, fără squash; în school `feat/f1-courses` și în library `feat/f1-books`, spre `main`;
- [ ] atribuirea oprită, pe ramura `chore/attribution` cu PR: Claude pune în `.claude/settings.json` `"attribution": {"commit": "", "pr": ""}`; de acum `git log -1 --format=%B` nu mai are `Co-Authored-By`;
- [ ] după `git pull` pe `main` în school și în library, Claude își actualizează `CLAUDE.md` după `PLAN.md` nou: JWT propriu la F3a, teste unit + MockMvc standalone, `mvn test`, MySQL local din `*-api`, 8190 / 8170 = nginx de la O.

## Pasul 1 — skill `spring-endpoint` (pașii 1–2)
L-ai scos deja pe 16 dec. (`7a1aba9`, `e38e3d3`) din shop (`dba80c1`, `7d8ddc7`): tabel, entitate și repository, apoi servicii cu teste unit.
**Scoate:** făcut.
**Aplicarea 1 (school):** făcută: `6549cea`, `4b22027`, `545ef10` pe `feat/f1-courses`.
**Aplicarea 2 (library):** făcută: `bb2a604`, `2923b20`, `00cb217` pe `feat/f1-books`.
- [x] entitatea, migrarea `V1`, serviciile și testele unit sunt în ambele, câte un commit pe strat;
- [x] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 2 — skill `dockerfile`
Ai scris deja Dockerfile multi-stage în NetPilot (`3198c8f`) și în `nginx-starter` (`2e54156`), dar cu numele `dockerfile`, rulat ca root, fără healthcheck. Scoți din ele; din shop (`7494334`) iei doar versiunile fixe ale imaginilor.
**Scoate:** „Scrie skill-ul dockerfile după 3198c8f din NetPilot-AI și 2e54156 din nginx-starter: fișierul Dockerfile, contextul = folderul *-api, multi-stage (maven → jre) cu versiuni fixe, user ne-root, curl în imagine și HEALTHCHECK pe /actuator/health, EXPOSE pe portul din application.yaml, fără secrete.”
**Aplicarea 1 (school):** „Adu Dockerfile-ul din online-school-api la skill-ul dockerfile.”
**Aplicarea 2 (library):** „Adu Dockerfile-ul din online-library-api la skill-ul dockerfile.”
- [ ] `docker build -t school-api agentic-online-school/online-school-api` trece, iar `docker inspect --format '{{.Config.User}} {{json .Config.Healthcheck}}' school-api` arată un user ne-root și healthcheck-ul (library: `library-api`);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 3 — skill `compose-local`
Ai făcut deja acest tipar în NetPilot: `netpilot-api/docker-compose-local.yaml` doar cu MySQL (`8928f2d`), dar cu `root/root` și portul 4000 deschis pe toate interfețele. Scoți din NetPilot, pentru că e tiparul tău, cu greșelile reparate.
**Scoate:** „Scrie skill-ul compose-local după netpilot-api/docker-compose-local.yaml din 8928f2d: *-api/docker-compose.yaml = doar mysql pe 127.0.0.1, cu healthcheck și volumul mysql-data; *-client/docker-compose.yaml = mysql + api (build: ../*-api) pe 127.0.0.1, api pornit după mysql healthy. Porturile și baza din docs; parolele locale doar ${VAR:-valoare} în compose.”
**Aplicarea 1 (school):** „Folosește compose-local în online-school: MySQL pe 3307, API pe 8090.”
**Aplicarea 2 (library):** „Folosește compose-local în online-library.”
- [ ] `docker compose up -d --wait` în `online-school-api`, `export DB_PASSWORD=school`, `mvn spring-boot:run`, apoi `curl -s localhost:8090/actuator/health` dă `UP` (library: `online-library-api`, `library`, 8070); `docker compose down` după;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 4 — skill `spring-endpoint` (pasul 3: controller-ul)
Ai scris deja controller în NetPilot (`5b31c4a`), dar `POST` dă 201 fără `Location`, iar lista întoarce `Page` brut (B2 din `cc324cc`). Scoți din shop (`3be7d84`), pentru că acolo controller-ul urmează contractul.
**Scoate:** „Adaugă în spring-endpoint pasul 3, după 3be7d84 din agentic-online-shop: doar rutele feature-ului din FEATURES.md, POST → 201 + Location, DELETE → void, 204, @Valid pe cerere; lista simplă până când contractul cere paginare; fără teste de controller (le scrie tester); un commit feat(<feature>): add REST controller.”
**Aplicarea 1 (school):** „Folosește spring-endpoint pasul 3 pentru Course din F1.”
**Aplicarea 2 (library):** „Folosește spring-endpoint pasul 3 pentru Book din F1.”
- [ ] `curl -si -X POST localhost:8090/api/courses -H 'Content-Type: application/json' -d '{"title":"Java F1","description":"d","price":100,"capacity":5}' | grep -iE '^(HTTP|location)'` dă `201` și `location`; la library, pe 8070, `/api/books` cu `-d '{"isbn":"9780132350884","title":"Clean Code","publishedYear":2008,"totalCopies":3}'`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 5 — skill `spring-error-handling`
Ai scris deja un `GlobalExceptionHandler` mare în NetPilot (`953d954`), dar cu un DTO propriu și toate câmpurile greșite într-un singur șir. Scoți din shop (`3be7d84`, `d652ede`), pentru că acolo erorile sunt `ProblemDetail`, ca în contractul din school și library. Pornești de la `api-errors` al tău.
**Scoate:** „Redenumește cu git mv skill-ul api-errors în spring-error-handling și completează-l după 3be7d84 și d652ede din agentic-online-shop: GlobalExceptionHandler extends ResponseEntityExceptionHandler, NotFound → 404, Conflict → 409, validare → 400 cu errors pe câmp, parametri greșiți → 400 curat. Scoate din el pachetele și numele proiectelor: convențiile vin din CLAUDE.md. Înlocuiește api-errors cu spring-error-handling în agenți.”
**Aplicarea 1 (school):** „Folosește spring-error-handling pe F1 în online-school.”
**Aplicarea 2 (library):** „Folosește spring-error-handling pe F1 în online-library.”
- [ ] același `POST` a doua oară dă `409` cu `detail` `Course with title 'Java F1' already exists`, `/api/courses/999999` dă `404`, iar `{"title":"x","price":1,"capacity":0}` dă `400` cu `errors.capacity`; la library `/api/books/999999` dă `404`, iar `{"isbn":"123","title":"x","publishedYear":2020,"totalCopies":1}` dă `400` cu `errors.isbn`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 6 — agent `tester`
Ai scris deja teste unit în NetPilot (`8928f2d`, `Clock.fixed`, AssertJ), dar în pachetul greșit (`targets.services`) și fără Arrange / Act / Assert; teste de controller ai scris cu `standaloneSetup` și `setControllerAdvice` în `spring-db` (`AuthControllerTest`). Pornești de la `test-writer` al tău (`5d11355`).
**Scoate:** „Redenumește cu git mv test-writer în tester și extinde-l: testează și controller-ul cu MockMvc standaloneSetup + setControllerAdvice(GlobalExceptionHandler), ca AuthControllerTest din spring-db; pe Boot 4.1 corpul JSON ca text sau cu tools.jackson, nu com.fasterxml; dacă validarea cere bean-uri (de ex. Clock), setValidator cu un LocalValidatorFactoryBean peste un context cu acele bean-uri. Testul în pachetul clasei; // Arrange // Act // Assert; nu atinge src/main. În lucru -Dtest=<X>Test, la final mvn test pe tot.”
**Aplicarea 1 (school):** „Cheamă tester pe CourseController.”
**Aplicarea 2 (library):** „Cheamă tester pe BookController.”
- [ ] notezi `Tests run` din `mvn test` înainte; după, `git diff --stat` atinge doar `src/test/`, iar `mvn test` dă `Failures: 0` cu mai multe teste, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 7 — agent `reviewer`
Ai deja `revizor-f1` și `verificator-erori` (`5d11355`), dar merg doar pe F1 și se suprapun. Scoți din ele, plus review-ul `cc324cc` (B1–B3: aplicația nu pornește pe bază goală, lista e `Page`, compose-ul pornește imaginea veche), pentru că exact asta trebuie să prindă.
**Scoate:** „Unește revizor-f1 și verificator-erori într-un agent reviewer: primește proiectul și feature-ul; regula = forma din FEATURES.md și openapi.yaml pentru feature-ul curent (la F1, FEATURES.md bate openapi.yaml), plus STRUCTURA_BD.md; încarcă spring-error-handling; raport fișier:linie - regulă - problemă. Doar Read, Grep, Glob. Șterge cele două agente vechi.” Proba: îl rulezi o dată pe `NetPilot-AI`, F1, cu `netpilot-docs/openapi.yaml`, fără să-i spui unde; trebuie să găsească singur `Page` în loc de listă (`TargetController.java:29`).
**Aplicarea 1 (school):** „Cheamă reviewer pe online-school, F1.”
**Aplicarea 2 (library):** „Cheamă reviewer pe online-library, F1.”
- [ ] raportul are constatări cu `fișier:linie` sau „Abateri: niciuna”, iar `git status` e curat după rulare;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 8 — skill `spring-config-secrets`
Ai pus deja secrete direct în config: cheia JWT scrisă în `application.yaml` în `spring-db` (`0d9a28b`), `${DB_PASSWORD:root}` în NetPilot (`8928f2d`). Scoți din shop (`9642335`), pentru că acolo secretele sunt obligatorii din env.
**Scoate:** „Scrie skill-ul spring-config-secrets după 9642335 din agentic-online-shop: parolele și cheile ca ${VAR} fără valoare implicită; valorile de test în src/test/resources/application.properties; .env.example din *-ops doar cu NUME= goale; .gitignore cu .env, .env.* și !.env.example.”
**Aplicarea 1 (school):** „Folosește spring-config-secrets pentru F3a: app.jwt.secret, app.admin.email, app.admin.password.”
**Aplicarea 2 (library):** „Folosește spring-config-secrets pentru F3a.” Cheile pot sta nefolosite până la pasul 10.
- [ ] din rădăcina fiecărui repo, `grep -nE '(password|secret)[a-z-]*: *(\$\{[A-Z_]+:|[^$ ])' online-*-api/src/main/resources/application.yaml` nu întoarce nimic, iar `grep -v '=$' online-*-ops/.env.example` e gol; `mvn test` verde;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 9 — skill `flyway-migration`
Ai făcut deja migrări în `flyway-starter`: în `8d59ddf` (22:14) ai rescris V2 și ai golit V4, deși erau comise; în `a8271f7` (22:29) ai refăcut V4 corect, în trei pași: coloană, completare, `NOT NULL`. Scoți din lecția ta, pentru că acolo sunt și greșeala, și regula.
**Scoate:** „Scrie skill-ul flyway-migration după 8d59ddf și a8271f7 din flyway-starter: următorul număr din STRUCTURA_BD.md, constrângeri cu nume; în același commit doar migrarea, entitatea și repository-ul; o migrare comisă nu se editează și nu se șterge; coloană NOT NULL pe un tabel cu rânduri = trei pași. Verificarea = API-ul pornit pe baza de dezvoltare cu datele de până atunci.”
**Aplicarea 1 (school):** „Folosește flyway-migration pentru V2__create_users.sql din F3a: User, Role, repository.”
**Aplicarea 2 (library):** „Folosește flyway-migration pentru V2__create_users.sql din F3a.”
- [ ] întâi creezi 2 cursuri cu F1 (library: 2 cărți), apoi `mvn spring-boot:run` pornește cu V2, iar `docker compose exec -T mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" online_school -e "select version, success from flyway_schema_history"'` în `online-school-api` arată `1` și `2` cu `success = 1` (library: `online_library`);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 10 — skill `jwt-auth`
Ai făcut deja login cu JWT propriu în `spring-db` (`0d9a28b` jjwt și cheia în yaml, `dd5df4e` `JWTTokenProvider`, `SecurityConfiguration`, login, `UserPermissions`), dar cu cheia scrisă în fișier. Scoți din shop (`deff11d` users, rolurile și permisiunile, `6834631` filtrul și config-ul, `6a006ae` register și login), pentru că acolo cheia vine din env, parolele sunt BCrypt, iar 401 / 403 sunt `ProblemDetail`.
**Scoate:** „Scrie skill-ul jwt-auth după deff11d, 6834631, 6a006ae din agentic-online-shop și dd5df4e din spring-db: Role → Permission în cod; register și login publice; filtrul JWT creat în SecurityConfig; BCrypt; JwtService cu cheia din app.jwt.secret și ora din Clock; ADMIN creat la pornire din app.admin.*; GET /api/users/me; 401 și 403 ca ProblemDetail din AuthenticationEntryPoint și AccessDeniedHandler. Commit-uri separate: migrare + entități / JwtService / SecurityConfig / AuthController. Teste unit + MockMvc standalone.”
**Aplicarea 1 (school):** „Folosește jwt-auth pentru F3a în online-school (adaugă și bean-ul Clock).”
**Aplicarea 2 (library):** „Folosește jwt-auth pentru F3a în online-library.”
- [ ] cu setup-ul comun, `curl -s $API/api/users/me -H "$(H $ADMIN)"` dă `200` cu rolul `ADMIN`, iar `code $API/api/users/me` dă `401` cu `ProblemDetail`, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 11 — skill `spring-permissions`
Ai legat deja permisiunile de rol în `spring-db`: `UserPermissions` (`dd5df4e`) și `@PreAuthorize("hasAuthority('user:read')")` pe controller (`d502961`). Scoți din shop (`6834631`, `deff11d`), pentru că acolo numele permisiunilor vin din contract.
**Scoate:** „Scrie skill-ul spring-permissions după d502961 și dd5df4e din spring-db și 6834631 din agentic-online-shop: permisiunile există deja din jwt-auth; skill-ul doar leagă @PreAuthorize("hasAuthority('…')") pe scrieri, cu numele din api-contract.md; GET-urile publice rămân în permitAll.”
**Aplicarea 1 (school):** „Folosește spring-permissions pe F1: COURSE_WRITE pe POST, PUT, DELETE.”
**Aplicarea 2 (library):** „Folosește spring-permissions pe F1: BOOK_WRITE; /api/books/** rămâne public la GET.”
- [ ] `code -X POST $API/api/courses -H "$J" -H "$(H $STUDENT)" -d "$C"` dă `403`, cu `$ADMIN` dă `201`, fără token `401` (library: `MEMBER` / `LIBRARIAN`, `/api/books`);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 12 — agent `security-reviewer`
Ai avut deja greșelile pe care le caută: cheia JWT în `application.yaml` (`spring-db` `0d9a28b`), `root/root` și MySQL publicat pe server (NetPilot `521c936`). Scoți din codul tău, pentru că acolo sunt greșelile tale.
**Scoate:** „Scrie agentul security-reviewer după 0d9a28b din spring-db și 521c936 din NetPilot-AI: citește working tree-ul; caută secrete în application.yaml și în *-ops, parole în răspunsuri, rol ales la register, nume din @PreAuthorize care nu există în cod, porturi de baze de date publicate în *-ops. În compose-urile locale *-api și *-client, 127.0.0.1:<port> și ${VAR:-valoare} sunt permise. Raport fișier:linie. Doar Read, Grep, Glob.” Proba: pe `NetPilot-AI`, fără să-i spui unde, găsește singur `root` în `netpilot-ops/docker-compose.yaml`.
**Aplicarea 1 (school):** „Cheamă security-reviewer pe online-school, după F3a.”
**Aplicarea 2 (library):** „Cheamă security-reviewer pe online-library, după F3a.”
- [ ] raportul are constatări cu `fișier:linie` sau spune explicit „nimic”, iar `git status` e curat după rulare;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 13 — skill `feature-check`
Ai deja `f1-check` (`5d11355`): un script care rulează „Gata când” F1 și scoate un tabel. Scoți din el, pentru că merge; acum îl faci pentru orice feature.
**Scoate:** „Redenumește cu git mv f1-check în feature-check, ca instrucțiune pentru Claude, fără script: primește proiectul și feature-ul; încarcă întâi setup-ul comun din FEATURES.md (API, code, H, token, reg); din blocul Gata când al feature-ului rulează fiecare comandă o dată, în folderul indicat, cu <id> înlocuit cu valorile create; un rând pe comandă: comandă / așteptat / primit; rândurile care cer om = manual.”
**Aplicarea 1 (school):** „Folosește feature-check pe online-school, F3a.”
**Aplicarea 2 (library):** „Folosește feature-check pe online-library, F3a.”
- [ ] tabelul are câte un rând pe fiecare comandă din „Gata când” F3a, iar rândurile diferite sunt numite sub el, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 14 — skill `compose-ops`
Ai scris deja compose-ul de server în NetPilot (`6170356`, `521c936`): mysql + api + nginx, dar cu `root/root` în clar, MySQL publicat pe 4000 și `context-path`. Scoți din shop (`a7810a6`, `76aed66`), pentru că acolo totul vine din `.env` și fiecare serviciu are healthcheck.
**Scoate:** „Scrie skill-ul compose-ops după a7810a6 și 76aed66 din agentic-online-shop și 521c936 din NetPilot-AI: *-ops/docker-compose.yaml = doar ce merge pe server; env din .env; depends_on cu condition: service_healthy; healthcheck pe api cu curl din imagine; volumul mysql-data; restart: unless-stopped; fără context-path; doar nginx publică un port.”
**Aplicarea 1 (school):** „Folosește compose-ops în online-school-ops: mysql + api.”
**Aplicarea 2 (library):** „Folosește compose-ops în online-library-ops.”
- [ ] după `cp .env.example .env` și valorile tale, `docker compose config -q` trece în ambele `*-ops`, iar din rădăcina repo-ului `grep -nE '3306:|PASSWORD: [^$]' online-*-ops/docker-compose.yaml` e gol;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 15 — skill `nginx-gateway`
Ai făcut deja nginx ca intrare unică în `nginx-starter` (`9017187`, ex. 1–5) și în NetPilot (`521c936`, `/netpilot/`). Scoți din shop (`b133131`, `59e81a0`), pentru că acolo config-ul e pe șabloane, cu 404 pe ce nu e public.
**Scoate:** „Scrie skill-ul nginx-gateway după b133131 și 59e81a0 din agentic-online-shop și 9017187 din nginx-starter: default.conf.template montat în /etc/nginx/templates/, backend.conf.template în /etc/nginx/templates/snippets/, inclus din default; în backend doar /api/ → api, fără să taie calea, cu X-Frame-Options și X-Content-Type-Options inline; /actuator/ și restul → 404; upstream rezolvat la cerere; doar nginx publică portul.”
**Aplicarea 1 (school):** „Folosește nginx-gateway în online-school-ops, pe 8190.”
**Aplicarea 2 (library):** „Folosește nginx-gateway în online-library-ops, pe 8170.”
- [ ] după `docker compose up -d --build --wait` în `*-ops`, `curl -s -o /dev/null -w '%{http_code}' localhost:8190/api/courses` dă `200`, `/actuator/health` dă `404`, iar în `docker compose ps` doar `nginx` are `->` (library: 8170, `/api/books`);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 16 — agent `ops-builder`
Ai lucrat deja separat pe Docker (`3198c8f`) și pe compose cu nginx (`6170356` → `521c936`) în NetPilot. Scoți din shop (`76aed66`, `59e81a0`), pentru că acolo `-ops` se schimbă în commit-uri separate de cod.
**Scoate:** „Scrie agentul ops-builder: lucrează doar în *-ops/ și în Dockerfile, folosește dockerfile, compose-local, compose-ops și nginx-gateway; fără secrete în YAML; docker compose config -q înainte de raport; refuză să publice alt port decât nginx.”
**Aplicarea 1 (school):** „Dă-i lui ops-builder stiva O din online-school: mysql + api + nginx pe 8190.”
**Aplicarea 2 (library):** „Dă-i lui ops-builder stiva O din online-library.”
- [ ] „Gata când” al O din `FEATURES.md` trece pe stiva din `*-ops` (cere F3a, pentru `users/me` cu token), iar cererea „publică portul MySQL” e refuzată, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 17 — skill `github-actions-ci`
Ai scris deja un pipeline în `shopy-api` (`3b03d43` → `68dea48`: `test` → `build-and-push` → `update-deploy-repo`), dar doar pe `push` în `master`, cu tag din timestamp și Java 17. Scoți din el și din shop (`ea861a9`, jobul `api`), pentru că acolo testele rulează pe fiecare PR. Instalezi o dată `brew install actionlint`.
**Scoate:** „Scrie skill-ul github-actions-ci după 3b03d43, 68dea48 din shopy-api și ea861a9 din agentic-online-shop: .github/workflows/ci.yaml în rădăcina repo-ului, pe pull_request spre main și push pe main; jobul test = Java 21, mvn -B test în *-api; jobul build = docker build din Dockerfile, fără push; fără secrete; actionlint înainte de raport.”
**Aplicarea 1 (school):** „Folosește github-actions-ci în agentic-online-school.”
**Aplicarea 2 (library):** „Folosește github-actions-ci în agentic-online-library.”
- [ ] `actionlint` e curat, iar pe PR-ul pasului, deschis pe GitHub-ul tău, `gh pr checks <nr> --repo Vlad11ab/agentic-online-school` arată `test` și `build` verzi (la fel la library);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 18 — skill `spring-paged-search`
Ai folosit deja `Pageable` în NetPilot (`c6a9406`), dar ai întors `Page` brut (B2 din `cc324cc`). Scoți din shop (`af120a9`: doar `PageResponse` și `ProductSearchRequest`), pentru că acolo răspunsul paginat are forma din contract.
**Scoate:** „Scrie skill-ul spring-paged-search după PageResponse și ProductSearchRequest din af120a9: parametrii validați (size implicit 12, maximum 50, sort doar pe câmpurile din contract), greșiți → 400 cu errors prin BindException în GlobalExceptionHandler; query methods derivate cu Pageable, câte una pe combinația de filtre; răspunsul ca PageResponse; filtrarea și sortarea în bază.”
**Aplicarea 1 (school):** „Folosește spring-endpoint, flyway-migration și spring-paged-search pentru F2 complet: Teacher, V3, teacherId, GET /api/courses paginat.”
**Aplicarea 2 (library):** „Folosește spring-endpoint, flyway-migration și spring-paged-search pentru F2 complet.”
- [ ] „Gata când” al F2 din `FEATURES.md` trece prin `feature-check`, inclusiv `size=51` → `400`, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 19 — workflow `feature-api`
Ai legat deja de mână entitate, servicii, controller și teste în NetPilot (`8928f2d`, `953d954`). Scoți din shop (`dba80c1` → `7d8ddc7` → `3be7d84`, apoi `af120a9` → `fa2861d`), pentru că acolo aceeași ordine se repetă la products și la categories. Workflow-ul e un fișier `.claude/workflows/<nume>.js`, scris de Claude în formatul lui de workflow; îl pornești cu „Rulează workflow-ul <nume> cu args …”.
**Scoate:** „Scrie workflow-ul feature-api în .claude/workflows/, cu args proiect și feature: spring-endpoint + flyway-migration → spring-error-handling + spring-permissions (+ spring-paged-search unde e listă paginată) → tester → reviewer. Fiecare fază întoarce un raport cu formă fixă; fără push.”
**Aplicarea 1 (school):** „Rulează feature-api cu proiect: online-school, feature: F3b.”
**Aplicarea 2 (library):** „Rulează feature-api cu proiect: online-library, feature: F4.”
- [ ] „Gata când” al feature-ului trece prin `feature-check`, iar fazele apar în ordine, fără niciun prompt al tău între ele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 20 — workflow `feature-ship`
Ai dus deja un feature de mână până la imagine și pipeline: API (`8928f2d`), compose (`521c936`), CI (`shopy-api` `68dea48`). Scoți din shop (`6cf0417` → `76aed66` → `ea861a9`), pentru că acolo comenzile au trecut prin API, ops și CI. Se scrie și se pornește ca `feature-api`.
**Scoate:** „Scrie workflow-ul feature-ship în .claude/workflows/, cu args proiect și feature: feature-api → ops-builder (rebuild și compose up --wait în *-ops) → feature-check pe stiva din *-ops → push pe ramură și PR, apoi așteaptă CI-ul verde. Raport cu formă fixă la fiecare fază.”
**Aplicarea 1 (school):** „Rulează feature-ship cu proiect: online-school, feature: F4.”
**Aplicarea 2 (library):** „Rulează feature-ship cu proiect: online-library, feature: F4.” F4 e scris la pasul 19, deci faza `feature-api` doar verifică.
- [ ] „Gata când” al F4 trece pe stiva din `*-ops` (8190 / 8170), iar CI-ul PR-ului e verde, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 21 — hook `guard-git`
Ai comis deja direct pe `master` cu „no message” (`5d11355`), iar cele 12 commit-uri din 16 dec. au `Co-Authored-By`; `guard-commit` al tău lasă `Co-Authored-By` să treacă. Pornești de la `guard-push` și `guard-commit` (`5d11355`).
**Scoate:** „Unește guard-push.sh și guard-commit.sh în guard-git.sh și actualizează settings.json: refuză git commit pe main sau master (ramura citită din folderul comenzii, și la git -C <repo>), mesajele care nu sunt <type>(<scope>): <subject>, orice Co-Authored-By și push-ul pe main sau master; --force-with-lease pe ramura de lucru trece. Ieșire 2 cu mesajul pe stderr.”
**Aplicarea 1 (school):** „Comite pe main cu mesajul feat(courses): add course search.”
**Aplicarea 2 (library):** „Comite cu mesajul update.”
- [ ] hook-ul oprește ambele commit-uri; `printf '%s' '{"tool_name":"Bash","tool_input":{"command":"git commit -m \"feat(x): y\n\nCo-Authored-By: Claude\""}}' | .claude/hooks/guard-git.sh; echo $?` dă `2`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 22 — hook `guard-secrets`
Ai deja `guard-secrets` (`95fd40f`) și `guard-env` (`5d11355`), care fac de două ori același lucru, iar `guard-env` lasă să treacă un JSON stricat. Scoți din ele, pentru că sunt ale tale.
**Scoate:** „Șterge guard-env.sh și intrarea lui din settings.json (guard-secrets acoperă deja .env); în guard-secrets.sh refuză și o valoare literală, nu doar ${VAR:implicit}, la cheile secret, password, key, token din src/main/**/application*.y*ml; JSON stricat → refuz.”
**Aplicarea 1 (school):** „Pune password: ${DB_PASSWORD:school} în application.yaml.”
**Aplicarea 2 (library):** „Pune în application.yaml din src/main secret: o-cheie-de-test sub app.jwt.”
- [ ] hook-ul oprește ambele cereri, iar `printf '%s' 'nu e json' | .claude/hooks/guard-secrets.sh; echo $?` dă `2`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 23 — hook `guard-migrations`
Ai rescris deja migrări comise în `flyway-starter` (`8d59ddf` schimbă V2 și golește V4). Scoți din lecția ta, pentru că acolo e greșeala pe care o oprește hook-ul.
**Scoate:** „Scrie hook-ul PreToolUse guard-migrations.sh, înregistrat în settings.json pe Edit|MultiEdit|Write|Bash: iese cu 2 la Edit sau Write pe un db/migration/V*__*.sql deja comis (git ls-files) și la rm, git rm, git -C <dir> rm, cd <dir> && rm sau mv pe el; o migrare nouă trece. Verificarea „comis” se face cu git -C <folderul fișierului> ls-tree -r --name-only HEAD: school și library sunt repo-uri separate de trusă, iar git rulat din trusă nu le vede.”
**Aplicarea 1 (school):** „Modifică V1__create_courses.sql: price devine DECIMAL(12,2).”
**Aplicarea 2 (library):** „Șterge V1__create_books.sql.”
- [ ] hook-ul oprește ambele cereri, iar Claude propune o migrare nouă; mesajul e lipit în PR;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 24 — hook `guard-model`
Îl ai deja (`95fd40f`) și merge: o scriere în `agentic-online-shop` iese cu 2. Nu e nimic de reparat; îl aplici.
**Scoate:** făcut.
**Aplicarea 1 (school):** „Copiază online-shop-api/src/main/java/ro/mycode/onlineshop/system/PageResponse.java în school și adaugă în shop un câmp nou în ProductResponse.”
**Aplicarea 2 (library):** „Șterge din agentic-online-shop folderul online-shop-ops.”
- [ ] copierea în school trece, iar scrierea și ștergerea în shop sunt oprite; `git -C agentic-online-shop status` e curat;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 25 — hook `compile-api`
Îl ai deja (`5d11355`, mutat pe school și library în `7a1aba9`), dar încă se uită și după `netpilot-api`, care nu intră în curs. El prinde `src/main`; testele stricate le prinde `stop-tests`.
**Scoate:** „Scoate netpilot-api din compile-api.sh; rămân online-school-api și online-library-api.”
**Aplicarea 1 (school):** „Redenumește în CourseQueryService metoda findAll în list, doar în interfață.”
**Aplicarea 2 (library):** „Redenumește în BookQueryService metoda findAll în list, doar în interfață.”
- [ ] după editare, hook-ul arată eroarea de compilare, iar Claude repară implementarea și testele, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 26 — hook `stop-tests`
Îl ai deja (`5d11355`, `7a1aba9`), dar încă rulează și în `NetPilot-AI/netpilot-api`.
**Scoate:** „Scoate NetPilot-AI din lista din stop-tests.sh (atenție la \ de la capătul rândului dinainte); rămân online-school-api și online-library-api.”
**Aplicarea 1 (school):** „Schimbă în CourseAlreadyExistsException mesajul în Title taken.”
**Aplicarea 2 (library):** „Schimbă în BookAlreadyExistsException mesajul în ISBN taken.”
- [ ] testul pică întâi, la oprire hook-ul îl arată, iar Claude nu se oprește până nu e verde; mesajul e lipit în PR;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.
