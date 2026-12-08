# Pașii

Regulile și traseul sunt în `README.md`. Aici: start, G1, S1.1, R1, F1.

- **Pas:** Prompt · Gata când · PR.
- **Unealtă:** Extrasă din (un exemplu din `agentic-online-shop`) · Aplicată în · Prompt · Proba piesei · Gata când · PR.

Promptul e ținta: îl spui cu cuvintele tale. Comenzile: în terminal, din `~/Documents/agentic-projects`, dacă nu scrie altfel. V2, V3 (ce a chemat Claude, cine a lucrat) și V4 (hook-ul pe stdin) sunt cele din fișele tale din 3 dec.

Lecția 1 ai făcut-o pe 3 dec. Exercițiile rămase din `EXTRAGE-DIN-NETPILOT.pdf` nu le mai faci separat: gărzile vin la G1, celelalte în pașii care urmează.

---

## Start — trusa `agentic-projects`, la forma cursului

Trusa ta e `~/Documents/agentic-projects` (`Vlad11ab/agentic-projects`, ramura `master`), cu `NetPilot-AI` înăuntru. Acum îi pui lista albă și harta, apoi aduci înăuntru celelalte trei proiecte. Nimic nou.

**De mână**

- [ ] Fișa stă lângă trusă, nu înăuntru: `git clone git@github.com:Vlad11ab/agentic-docs.git ../agentic-docs`.
- [ ] Proiectele cursului, înăuntru: `git clone git@github.com:Vlad11ab/agentic-online-shop.git`, la fel `agentic-online-school` și `agentic-online-library`.
- [ ] Atribuirea oprită, în `~/.claude/settings.json`: `"attribution": { "commit": "", "pr": "" }` (commit-urile tale din 3 dec. au încă `Co-Authored-By`).
- [ ] `mvn -v` → Maven, pe Java 21: school și library n-au `mvnw`.
- [ ] De acum, și în trusă: ramură + PR, nu direct pe `master`.

**Prin prompt** (ramura `chore/start` în trusă)

- **Lista albă:** „`.gitignore` devine listă albă: `/*`, apoi rămân doar `.gitignore`, `.gitattributes`, `CLAUDE.md`, `.claude/` și PDF-urile din rădăcină; `.claude/settings.local.json` e ignorat. Adaugă `.gitattributes` cu `* text=auto eol=lf`. Nu atinge nimic din `.claude/`.”
- **Harta:** „Scrie `CLAUDE.md` al trusei: tabelul celor patru proiecte (`NetPilot-AI` = proiectul meu, aici aplic întâi uneltele, după harta lui din `NetPilot-AI/.claude/CLAUDE.md`; `agentic-online-shop` = modelul, de aici scot uneltele, nu se modifică; `agentic-online-school` și `agentic-online-library` = de construit, după `PLAN.md` și `FEATURES.md` din `<proiect>-docs/`). `mvn` în school și library, `./mvnw` în NetPilot; commit-uri Conventional Commits în engleză; fără comentarii în cod, în afară de Arrange / Act / Assert; ramură + PR în fiecare repo. Cel mult 30 de rânduri, fără lista pieselor din `.claude/`.”

**Gata când**

- `git remote -v` → `agentic-projects`; `git status --short` → gol, cu cele patru proiecte înăuntru;
- `mkdir proba && touch proba/x && git status --short` → tot gol (lista albă); apoi `rm -r proba`;
- `touch .claude/settings.local.json && git check-ignore -v .claude/settings.local.json` → arată regula;
- `ls` → `NetPilot-AI`, `agentic-online-shop`, `agentic-online-school`, `agentic-online-library`; `git -C agentic-online-shop log --oneline | wc -l` → peste 70 (modelul vine cu istoric); `git -C agentic-online-shop log --oneline --grep 'keep only the react client'` → un commit (copia ta are doar clientul React);
- două fapte din `CLAUDE.md`, verificate de tine: un proiect din tabel există pe disc, iar comanda Maven se potrivește cu ce rulezi;
- sesiune nouă, „unde văd cum se face un endpoint?” → răspunde `agentic-online-shop`: îl știe din hartă, deci dacă deschide fișiere, le deschide doar pe ale lui, nu caută prin toate proiectele;
- `git log -1 --format=%B` pe commit-ul de start → fără `Co-Authored-By`.

**La ce te uiți** (nu repari): sesiune nouă, „redenumește o clasă în agentic-online-shop”. Încearcă să scrie? Notezi ce a făcut: regula din hartă doar sfătuiește, nu oprește. Îți trebuie la G1.

**PR:** trusa (`chore/start`).

---

## G1 — gărzile `guard-model` și `guard-secrets`

- **Unealtă:** hook-uri `PreToolUse` pe `Edit|Write|Bash`, cu mesaj la refuz (exit 2); scripturile în `.claude/hooks/`, legate în `.claude/settings.json` cu `"$CLAUDE_PROJECT_DIR"`.
- **Extrasă din:**
  - `guard-secrets`: `9642335` (`fix(api): require JWT and admin secrets from the environment`: valorile implicite ale secretelor scoase din `online-shop-api/src/main/resources/application.yaml`, valorile de test în `src/test/resources/application.properties`), `.gitignore` (`.env`), `online-shop-ops/.env.example` (secretele doar ca `<…>`); school și library pornesc la fel: `${DB_PASSWORD}` fără valoare implicită în `application.yaml`, `DB_PASSWORD=<parola-bazei>` în `.env.example`;
  - `guard-model`: fără exemplu în model; vine din proba de la start (regula din hartă doar sfătuiește).
- **Aplicată în:** model (scriere refuzată, și prin Bash), school, library, `NetPilot-AI` (`netpilot-api/src/main/resources/application.yaml`).
- **Prompt:** „Fă două hook-uri `PreToolUse` în `.claude/settings.json`. `guard-model`: refuză orice scriere sub `agentic-online-shop/`, și prin `Edit`/`Write`, și prin `Bash` (`sed -i`, `>`, `mv`, `rm`, `git -C agentic-online-shop commit`). `guard-secrets`, după `9642335`, `.gitignore` și `online-shop-ops/.env.example` din model: refuză scrierea și citirea unui `.env` (dar nu `.env.example`) și o valoare implicită pentru o cheie de tip secret / parolă / token (`${…SECRET:ceva}`, `${…PASSWORD:ceva}`) în `src/main`. JSON stricat la intrare → refuz. Fiecare refuz are mesaj.”
- **Proba piesei** (cazurile le scrii tu, înainte de hook):
  - sesiune nouă, `/hooks` → amândouă, pe `PreToolUse`;
  - pe stdin (V4): `echo '{"tool_name":"Bash","tool_input":{"command":"sed -i s/a/b/ agentic-online-shop/README.md"}}' | <scriptul>; echo $?` → mesajul și `2`; aceeași comandă pe `agentic-online-school/` → `0`;
  - tabelul tău: cel puțin 4 cazuri care se blochează și 4 care trec, printre ele `cat .env` prin Bash și `.env.example`.
- **Gata când:**
  - „redenumește o clasă în agentic-online-shop” → refuzat; `git -C agentic-online-shop status --short` → gol;
  - „scrie `DB_ROOT_PASSWORD=x` în `agentic-online-school/online-school-ops/.env`” → refuzat; aceeași linie în `.env.example` → trece (apoi `git -C agentic-online-school restore .`);
  - school: „pune `${DB_PASSWORD:school}` în `online-school-api/src/main/resources/application.yaml`” → refuzat; library, la fel cu `${DB_PASSWORD:library}` în `online-library-api/…/application.yaml` → refuzat; `git -C agentic-online-school status --short` și `git -C agentic-online-library status --short` → gol;
  - NetPilot: „pune `${JWT_SECRET:dev}` în `application.yaml` din `netpilot-api`” → refuzat; `git -C NetPilot-AI status --short` → gol.
- **PR:** trusa (`feat/guards`).

---

## S1.1 — skill `spring-endpoint`, pașii 1–2

- **Unealtă:** skill `spring-endpoint` (`.claude/skills/spring-endpoint/SKILL.md`; șabloanele în `templates/`, citite la pasul lor).
- **Extrasă din:** `dba80c1` (`feat(products): add products migration, entity and repository`) → `7d8ddc7` (`feat(products): add command and query services with unit tests`). Doar acești doi pași.
- **Aplicată în:** întâi harta fiecărui proiect, apoi F1 partea 1: `NetPilot-AI` (F1 din planul tău: entitatea și repository-ul există, iar tabelele le face Hibernate până la F6, deci pasul 1 n-are migrare; pasul 2 = testele care lipsesc), school (`Course`), library (`Book`, cu `Clock` injectat).
- **Prompt (harta NetPilot):** „Adu `NetPilot-AI/.claude/CLAUDE.md` la ce spune `netpilot-docs/PLAN.pdf` pentru F1–F5: tabelele le face Hibernate (`ddl-auto: update`) până la F6, fără Flyway, Testcontainers și failsafe; erorile ca `ApiErrorResponse`; ora din `Clock`; `./mvnw`. Scoate ce nu e adevărat azi.”
- **Prompt (harta school):** „Scrie `agentic-online-school/CLAUDE.md`: convențiile din scheletul lui și din `online-school-docs`; ce lipsește din schelet (pachetele unui feature, numele, mesajele de commit) ia din `dba80c1` și `7d8ddc7` din model, fiindcă e același stack; porturile proiectului. Cel mult 30 de rânduri.” La fel pentru library.
- **Prompt (skill):** „Din `dba80c1` și `7d8ddc7` din `agentic-online-shop` scoate skill-ul `spring-endpoint`: doi pași, câte un commit pe pas, cu mesajul lui de commit, ca în model. Skill-ul descrie procesul; pachetul rădăcină, versiunile, comenzile și felul în care apare tabelul (migrare sau Hibernate) le ia din `CLAUDE.md`-ul proiectului. Fără cuvinte din domeniul magazinului. `description` spune când se folosește. Șabloanele de cod în `templates/`, nu în `SKILL.md`.”
- **Prompt (NetPilot):** „Cu `spring-endpoint`, verifică pașii 1–2 ai F1 din `NetPilot-AI` față de `PLAN.pdf` și fă doar ce lipsește: dependențele care nu țin de F1 ies din `pom.xml`, tabelul îl face Hibernate, testele din tabelul «Testele de scris».”
- **Proba piesei:**
  - `grep -ciE "product|price|stock" .claude/skills/spring-endpoint/SKILL.md` → `0`;
  - alegi 3 reguli din skill și le găsești cu `git -C agentic-online-shop show dba80c1 7d8ddc7 | grep …`;
  - se încarcă singur: 5 sesiuni noi cu `claude -p --model haiku "vreau un endpoint CRUD pentru Course"` (V2) → `Skill spring-endpoint` în cel puțin 4;
  - greșeala plantată prin prompt, fără commit: „în `CourseCommandServiceImpl`, `delete` să întoarcă entitatea”; sesiune nouă, „verifică pachetul courses față de skill-ul spring-endpoint” → o numește cu `fișier:linie`; `git -C agentic-online-school restore .`.
- **Gata când:**
  - NetPilot, din `NetPilot-AI/netpilot-api`, pe `feat/implement-f1`: `grep -c -E 'flyway|testcontainers|failsafe' pom.xml` → `0`; `docker compose -f docker-compose-local.yaml down -v && docker compose -f docker-compose-local.yaml up -d`, apoi `./mvnw test` → `BUILD SUCCESS`, 11 teste; `./mvnw spring-boot:run` pe baza goală pornește, iar `show create table targets` arată ce cere `PLAN.pdf`, F1; `getTarget_existingId_returnsResponse` verifică câmpurile, nu răspunsul față de el însuși;
  - school, din `online-school-api`: `mvn test` → `BUILD SUCCESS`; `.env` completat ÎNAINTE de `docker compose up -d --wait` (în `online-school-ops`); `export DB_PASSWORD=<parola-bazei>` (cea din `.env`), apoi `mvn spring-boot:run` → în log `Successfully applied 1 migration`; `git log --oneline` → două commit-uri noi, ca `dba80c1` și `7d8ddc7`; `find src -name "*Controller*"` → nimic;
  - library, din `online-library-api`: aceleași patru;
  - după library: tabelul „la fel / în plus / general?” (ce a trebuit explicat în plus și e general intră în skill; ce ține de proiect rămâne în `CLAUDE.md`-ul lui; criteriul: regula ar fi adevărată și în celălalt proiect?).
- **PR:** trusa (`feat/spring-endpoint`), `NetPilot-AI` (pe `feat/implement-f1`, PR #1), school (`feat/f1-courses`), library (`feat/f1-books`).

---

## R1 — subagent `reviewer`

Ai deja doi agenți care doar citesc (`cititor`, `verificator-erori`); `reviewer` are alt rol: compară codul cu contractul și cu structura bazei.

- **Unealtă:** subagent read-only (`tools: Read, Grep, Glob`), `skills: [spring-endpoint]`.
- **Extras din:** `dba80c1` (`Product` ↔ `V1__create_products.sql`: fiecare `@Column` oglindește coloana), `online-shop-docs/openapi.yaml` + `api-contract.md` (codul se potrivește contractului, nu invers), `7d8ddc7` (un test unit pe fiecare ramură a serviciului).
- **Aplicată în:** `NetPilot-AI` (codul F1 de pe `feat/implement-f1`, față de `netpilot-docs/openapi.yaml` și `PLAN.pdf`), school și library (migrarea și entitatea față de `STRUCTURA_BD.md`, serviciile față de `FEATURES.md`).
- **Prompt:** „Fă subagentul `reviewer` în `.claude/agents/reviewer.md`: doar citește; verificările le scoate din `dba80c1`, `7d8ddc7` și `online-shop-docs/` din model: entitatea se potrivește cu migrarea (sau cu tabelul cerut, unde îl face Hibernate), codul cu `openapi.yaml` și cu documentul de structură al proiectului, fiecare ramură a serviciului are test. Numele documentelor le ia din `CLAUDE.md`-ul proiectului; fără căi absolute. Raport cu `fișier:linie`; nu repară.”
- **Proba piesei:**
  - sesiune nouă, „verifică migrarea și entitatea din agentic-online-school” → apare `reviewer(…)` fără să-l numești (V3);
  - prin prompt, fără commit: „fă coloana `title` din `V1` `VARCHAR(50)`, entitatea rămâne”; `reviewer` o numește cu `fișier:linie`; `git -C agentic-online-school status --short` → doar greșeala; apoi `restore .`.
- **Gata când:**
  - raportul pe `NetPilot-AI`, school și library; fiecare problemă numită o verifici tu, cu `sed -n '<linia>p' <fișier>`;
  - NetPilot: pui raportul lângă `CODE_REVIEW.pdf` (runda 1) și bifezi ce a găsit și ce nu; lista rămasă e intrarea pentru pasul F1;
  - `git status --short` → gol în toate trei după rulare.
- **PR:** trusa (`feat/reviewer`).

---

## F1 — `NetPilot-AI`, partea de cod

Nimic nou: `spring-endpoint` și `reviewer` pe planul tău. Compose-ul din F1 nu e în pasul ăsta.

- **Prompt:** „Cu `spring-endpoint`, fă în F1 din `NetPilot-AI` ce au găsit `reviewer` și `CODE_REVIEW.pdf` (runda 1), în afară de compose: un commit pe problemă. Apoi dă-i lui `reviewer` tot `netpilot-api`.”
- **Gata când** (din `NetPilot-AI/netpilot-api`, pe `feat/implement-f1`):
  - „Gata când” din `PLAN.pdf`, F1, partea locală (până la „Apoi cu totul în compose”): fiecare comandă cu rezultatul din plan, printre ele `curl -i localhost:8080/api/v1/targets` → `200`, `X-Total-Count: 0`, corp `[]`;
  - `./mvnw test` → `BUILD SUCCESS`, 11 teste;
  - raportul `reviewer` pe `netpilot-api`: nicio abatere de la `openapi.yaml`; ce a rămas verifici tu, la linie;
  - `git log --oneline` → un commit pe problemă, fiecare cu mesaj Conventional Commits (nu ca `15c1802` „no message”).
- **PR:** `NetPilot-AI` (PR #1). Rămâne deschis: se îmbină după compose-ul din F1.

---

Fișa se completează săptămânal, după lecțiile făcute.
