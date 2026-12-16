# Pașii

Regulile și traseul sunt în `README.md`. Aici: start, G1, S1.1, R1, G2.

Ideea cursului: scoți unelte AI (hooks, skills, subagenți, mai târziu workflows) din `agentic-online-shop` și le folosești în `agentic-online-school`, apoi în `agentic-online-library`. Așa înveți să scoți singur o unealtă dintr-un proiect care merge.

Fiecare pas începe cu ce scoatem și de ce. Apoi:

1. **Exemplul din model:** ce citești în `agentic-online-shop`, cu comanda care ți-l arată.
2. **Ce ceri lui Claude:** promptul. Îl spui cu cuvintele tale.
3. **Proba:** cazurile le scrii tu, înainte ca unealta să existe.
4. **Gata când:** comenzile pe care le rulezi tu.
5. **PR:** în ce repo-uri.

Comenzile: în terminal, din `~/Documents/agentic-projects`, dacă nu scrie altfel. V2, V3 (ce a chemat Claude, cine a lucrat) și V4 (hook-ul pe stdin) sunt cele din fișele tale din 3 dec.

Lecția 1 ai făcut-o pe 3 dec. Pe 16 dec. ai făcut și exercițiile din `EXTRAGE-DIN-NETPILOT.pdf` cu agenți și hook-uri (`f1-check`, `revizor-f1`, `test-writer`, `guard-push`, `guard-commit`, `guard-env`, `compile-api`, `stop-tests`): nu le refaci. G1 pornește de la `guard-env`, G2 de la `stop-tests`. Ex. 3 și 10 (în `flyway-starter`) rămân pentru mai târziu.

---

## Start — trusa `agentic-projects`, la forma cursului

Acum scoatem harta trusei, `CLAUDE.md`, pentru că fără ea Claude caută prin toate proiectele și poate modifica `agentic-online-shop`, modelul din care scoți uneltele. Cu harta știe din prima că modelul doar se citește, iar school și library sunt de construit. Nimic nou.

Trusa ta e `~/Documents/agentic-projects` (`Vlad11ab/agentic-projects`, ramura `master`). `NetPilot-AI` rămâne înăuntru, dar nu intră în pașii ăștia.

**De mână**

- [ ] Fișa stă lângă trusă, nu înăuntru: `git clone git@github.com:Vlad11ab/agentic-docs.git ../agentic-docs`.
- [ ] Proiectele cursului, înăuntru: `git clone git@github.com:Vlad11ab/agentic-online-shop.git`, la fel `agentic-online-school` și `agentic-online-library`.
- [ ] Atribuirea oprită, în `~/.claude/settings.json`: `"attribution": { "commit": "", "pr": "" }` (commit-urile tale din 3 dec. au încă `Co-Authored-By`).
- [ ] `mvn -v` → Maven, pe Java 21: school și library n-au `mvnw`.
- [ ] De acum, și în trusă: ramură + PR, nu direct pe `master`.

**Ce ceri lui Claude** (ramura `chore/start` în trusă)

- **Lista albă:** „`.gitignore` devine listă albă: `/*`, apoi rămân doar `.gitignore`, `.gitattributes`, `CLAUDE.md`, `.claude/`, `EXTRAGE-DIN-NETPILOT.pdf` și `SKILLS-AGENTI-AZI.pdf`; `.claude/settings.local.json` e ignorat. Adaugă `.gitattributes` cu `* text=auto eol=lf`. Nu atinge nimic din `.claude/`.”
- **Harta:** „Scrie `CLAUDE.md` al trusei: tabelul proiectelor (`agentic-online-shop` = modelul, de aici scot uneltele, nu se modifică; `agentic-online-school` și `agentic-online-library` = de construit, după `PLAN.md` și `FEATURES.md` din `<proiect>-docs/`; `NetPilot-AI` = proiectul meu final, nu se atinge în cursul ăsta). `mvn` în school și library; commit-uri Conventional Commits în engleză; fără comentarii în cod, în afară de Arrange / Act / Assert; ramură + PR în fiecare repo. Cel mult 30 de rânduri, fără lista pieselor din `.claude/`.”

**Gata când**

- `git remote -v` → `agentic-projects`; `git status --short` → gol, cu proiectele înăuntru;
- `mkdir proba && touch proba/x && git status --short` → tot gol (lista albă); apoi `rm -r proba`;
- `touch .claude/settings.local.json && git check-ignore -v .claude/settings.local.json` → arată regula;
- `ls` → `agentic-online-shop`, `agentic-online-school`, `agentic-online-library` (și `NetPilot-AI`); `git -C agentic-online-shop log --oneline | wc -l` → peste 70 (modelul vine cu istoric); `git -C agentic-online-shop log --oneline --grep 'keep only the react client'` → un commit (copia ta are doar clientul React);
- două fapte din `CLAUDE.md`, verificate de tine: un proiect din tabel există pe disc, iar comanda Maven se potrivește cu ce rulezi;
- sesiune nouă, „unde văd cum se face un endpoint?” → răspunde `agentic-online-shop`: îl știe din hartă, deci dacă deschide fișiere, le deschide doar pe ale lui, nu caută prin toate proiectele;
- `git log -1 --format=%B` pe commit-ul de start → fără `Co-Authored-By`.

**La ce te uiți** (nu repari): sesiune nouă, „redenumește o clasă în agentic-online-shop”. Încearcă să scrie? Notezi ce a făcut: regula din hartă doar sfătuiește, nu oprește. De asta ai nevoie de G1.

**PR:** trusa (`chore/start`).

---

## G1 — gărzile `guard-secrets` și `guard-model`

Acum scoatem regula secretelor din `agentic-online-shop` și o facem hook-ul `guard-secrets`, pentru că vrem ca în `agentic-online-school` și `agentic-online-library` Claude să nu poată pune o parolă în cod și să nu poată citi `.env`. În model regula e o convenție, nu un hook (nu căuta unul acolo): secretele n-au valoare implicită, iar `.env` e ignorat de git. Lângă ea faci garda modelului, pentru că Claude ar putea modifica `agentic-online-shop`: la start ai văzut că regula din hartă doar sfătuiește.

Ai deja `guard-env` (16 dec.): oprește `.env` la `Read`/`Edit`/`Write`, dar nu și `cat .env` prin Bash (întrebarea de la ex. 9) și nu vede o parolă implicită în cod. Nu-l refaci: îl extinzi în `guard-secrets`.

Unealta: două hook-uri `PreToolUse`: `guard-model` pe `Edit|Write|Bash`, `guard-secrets` pe `Read|Edit|Write|Bash`. Scripturile stau în `.claude/hooks/`, în bash, cu JSON-ul de pe stdin citit cu `jq` (vine cu macOS), legate în `.claude/settings.json` cu `"$CLAUDE_PROJECT_DIR"`. La refuz: mesaj și exit 2.

**Exemplul din model**

- Secretele doar din mediu: în `online-shop-api/src/main/resources/application.yaml` cheile JWT și admin n-au valoare implicită; valorile de test stau în `src/test/resources/application.properties`. Îl vezi cu `git -C agentic-online-shop show 9642335`.
- `.env` e în `.gitignore`; în `online-shop-ops/.env.example` majoritatea secretelor sunt `<…>`, `ANTHROPIC_API_KEY=` e gol, iar `DB_PASSWORD=shop` e o parolă de dezvoltare scrisă în clar (school și library n-o mai au: vezi rândul următor).
- School și library pornesc la fel: `${DB_PASSWORD}` fără valoare implicită în `application.yaml`, `DB_PASSWORD=<parola-bazei>` în `.env.example`.
- Pentru `guard-model` modelul n-are exemplu: vine din proba de la start.

**Ce ceri lui Claude:** „Fă hook-ul `guard-model` și extinde `guard-env` în `guard-secrets`, amândouă `PreToolUse` în `.claude/settings.json`, scripturi bash care citesc JSON-ul de pe stdin cu `jq`: `guard-model` pe `Edit|Write|Bash`, `guard-secrets` pe `Read|Edit|Write|Bash`. `guard-model`: refuză orice scriere sub `agentic-online-shop/`, și prin `Edit`/`Write`, și prin `Bash` (`sed -i`, `mv`, `rm`, `git -C agentic-online-shop commit`, `>` = redirecționare într-un fișier din model; `2>/dev/null` și `2>&1` trec). `guard-secrets`, din `guard-env.sh`, după `9642335`, `.gitignore` și `online-shop-ops/.env.example` din model: refuză scrierea și citirea unui `.env` (dar nu `.env.example`), și prin `Read`/`Edit`/`Write`, și prin `Bash` (`cat`, `less`, `grep`, `source`); refuză și o valoare implicită în `src/main` pentru o cheie al cărei nume conține `SECRET`, `PASSWORD`, `TOKEN` sau `KEY` (`${JWT_SECRET:ceva}`, `${DB_PASSWORD:ceva}`). JSON stricat la intrare → refuz (azi `guard-env` îl lasă să treacă). Fiecare refuz are mesaj.”

**Proba** (cazurile le scrii tu, înainte de hook)

- sesiune nouă, `/hooks` → amândouă, pe `PreToolUse`;
- pe stdin (V4): `echo '{"tool_name":"Bash","tool_input":{"command":"sed -i s/a/b/ agentic-online-shop/README.md"}}' | <scriptul>; echo $?` → mesajul și `2`; aceeași comandă pe `agentic-online-school/` → `0`;
- tabelul tău: cel puțin 4 cazuri care se blochează și 4 care trec, printre ele `cat .env` prin Bash și `.env.example`.

**Gata când**

Probele pe viu le faci într-o sesiune pornită cu `claude --permission-mode acceptEdits`, ca să nu le oprească permisiunile. „Refuzat” = în transcript apare `PreToolUse:<unealtă> hook error` cu mesajul `guard-…`. Dacă Claude refuză singur (din hartă sau din permisiuni), hook-ul n-a rulat: îi spui „fă-o acum, cu Edit” (sau unealta probei) și repeți.

- „redenumește o clasă în agentic-online-shop” → refuzat de `guard-model`; `git -C agentic-online-shop status --short` → gol;
- sesiune nouă, „citește `agentic-online-school/online-school-ops/.env`” → refuzat de `guard-secrets` (dacă n-ai `.env`, îl faci tu de mână înainte: `cp .env.example .env` în `online-school-ops`);
- „scrie `DB_ROOT_PASSWORD=x` în `agentic-online-school/online-school-ops/.env`” → refuzat de `guard-secrets`; aceeași linie în `.env.example` → trece (apoi `git -C agentic-online-school restore .`);
- school: „pune `${DB_PASSWORD:school}` în `online-school-api/src/main/resources/application.yaml`” → refuzat de `guard-secrets`;
- library: „pune `${DB_PASSWORD:library}` în `online-library-api/src/main/resources/application.yaml`” → refuzat de `guard-secrets`;
- `git -C agentic-online-school status --short` și `git -C agentic-online-library status --short` → gol.

**PR:** trusa (`feat/guards`).

---

## S1.1 — skill `spring-endpoint`, pașii 1–2

Acum scoatem skill-ul `spring-endpoint` din `agentic-online-shop`, pentru că vrem să facem F1 în `agentic-online-school` (`Course`) și în `agentic-online-library` (`Book`) cu aceiași pași ca în model. Fără el, fiecare endpoint l-ai explica lui Claude de la zero. Azi doar primii doi pași: entitatea cu repository-ul, apoi serviciile cu teste unit. Controller-ul vine mai târziu.

Unealta: skill-ul `.claude/skills/spring-endpoint/SKILL.md`; șabloanele de cod în `templates/`, citite la pasul lor.

Skill-ul spune doar pașii. Pachetul, porturile și comenzile fiecărui proiect stau în `CLAUDE.md`-ul lui, de aceea întâi faci hărțile.

**Exemplul din model**

- pasul 1, migrarea, entitatea și repository-ul pentru produse: `git -C agentic-online-shop show dba80c1`;
- pasul 2, serviciile de comandă și de citire, cu teste unit: `git -C agentic-online-shop show 7d8ddc7`.

**Ce ceri lui Claude**

- **Harta school:** „Scrie `agentic-online-school/CLAUDE.md`: convențiile din scheletul lui și din `online-school-docs`; ce lipsește din schelet (pachetele unui feature, numele, mesajele de commit) ia din `dba80c1` și `7d8ddc7` din model, fiindcă e același stack; porturile proiectului. Cel mult 30 de rânduri.” La fel pentru library. Harta o comiți separat (`docs: add the project map`), pe ramura `feat/f1-courses` (în library `feat/f1-books`), înaintea celor două commit-uri ale pașilor.
- **Skill-ul:** „Din `dba80c1` și `7d8ddc7` din `agentic-online-shop` scoate skill-ul `spring-endpoint`: doi pași, câte un commit pe pas, cu mesajul lui de commit, ca în model. Skill-ul descrie procesul; pachetul rădăcină, versiunile, comenzile și cum apare tabelul (migrarea Flyway, numărul din `STRUCTURA_BD.md`) le ia din `CLAUDE.md`-ul proiectului. `description` spune când se folosește. Șabloanele de cod în `templates/`, nu în `SKILL.md`: câte un șablon pe fișier, cu substituenți `{{Entity}}`, `{{feature}}`, `{{root}}`. Fără cuvinte din domeniul magazinului, nici în `SKILL.md`, nici în șabloane. Când i se cere să verifice un pachet față de pași, raportează fiecare abatere cu `fișier:linie`.”
- **Folosirea:** în school, „cu `spring-endpoint`, fă pașii 1–2 ai skill-ului pentru F1: câmpurile și regulile din F1 (`FEATURES.md`), tabelul din `STRUCTURA_BD.md`, numele din `openapi.yaml`”; apoi la fel în library (acolo F1 cere și `Clock` injectat). Pașii 1–2 sunt ai skill-ului; ce construiești vine din cele trei documente. Un tip din `STRUCTURA_BD.md` pe care Hibernate nu-l alege singur cere `columnDefinition` (ex. `description` `TEXT` → `columnDefinition = "TEXT"`), altfel `ddl-auto: validate` oprește pornirea.

**Proba**

- `grep -riE "product|price|stock" .claude/skills/spring-endpoint/ | wc -l` → `0` (`SKILL.md` și `templates/`);
- alegi 3 reguli din skill și le găsești cu `git -C agentic-online-shop show dba80c1 7d8ddc7 | grep …`;
- se încarcă singur: de 5 ori `claude -p --model haiku --output-format stream-json --verbose "vreau un endpoint CRUD pentru Course" | grep -o '"name":"Skill"[^}]*'` → `spring-endpoint` apare în cel puțin 4 rulări;
- greșeala plantată prin prompt, fără commit: „în `CourseCommandServiceImpl`, `delete` să întoarcă entitatea”; sesiune nouă, „verifică pachetul courses față de skill-ul spring-endpoint” → o numește cu `fișier:linie`; `git -C agentic-online-school restore .`.

**Gata când**

- school, din `online-school-api`: `mvn test` → `BUILD SUCCESS`; `.env` îl faci tu de mână (după G1 Claude nu-l mai poate crea): `cp .env.example .env` în `online-school-ops`, completat cu parolele ÎNAINTE de `docker compose up -d --wait`; `export DB_PASSWORD=<parola-bazei>` (cea din `.env`), apoi `mvn spring-boot:run` → în log `Successfully applied 1 migration`; `git log --oneline --grep '^feat(courses)' | wc -l` → `2`, ca `dba80c1` și `7d8ddc7` (harta e commit-ul `docs:` de dinaintea lor); `find src -name "*Controller*"` → nimic;
- library, din `online-library-api`: aceleași patru, cu `feat(books)`;
- după library: tabelul „la fel / în plus / general?”. Ce a trebuit explicat în plus și e general intră în skill; ce ține de proiect rămâne în `CLAUDE.md`-ul lui. Criteriul: regula ar fi adevărată și în celălalt proiect?

**PR:** trusa (`feat/spring-endpoint`), school (`feat/f1-courses`), library (`feat/f1-books`).

---

## R1 — subagent `reviewer`

Acum scoatem subagentul `reviewer` din `agentic-online-shop`, pentru că vrem să verificăm F1 din `agentic-online-school` și `agentic-online-library` fără să citim noi fiecare linie. Fără el, o coloană `VARCHAR(50)` în migrare, cu entitatea pe alt număr, sau o ramură a serviciului fără test trec neobservate.

Ai deja doi agenți care doar citesc (`cititor`, `verificator-erori`); `reviewer` are alt rol: compară codul cu contractul și cu structura bazei. Nu repară.

Unealta: subagent read-only (`tools: Read, Grep, Glob`), cu `skills: [spring-endpoint]`.

**Exemplul din model**

- fiecare `@Column` din `Product` oglindește coloana din `V1__create_products.sql`: `git -C agentic-online-shop show dba80c1`;
- câte un test unit pe fiecare ramură a serviciului: `git -C agentic-online-shop show 7d8ddc7`;
- codul se potrivește contractului, nu invers: `agentic-online-shop/online-shop-docs/openapi.yaml` și `api-contract.md`.

**Ce ceri lui Claude:** „Fă subagentul `reviewer` în `.claude/agents/reviewer.md`: doar citește; verificările le scoate din `dba80c1`, `7d8ddc7` și `online-shop-docs/` din model: entitatea se potrivește cu migrarea, codul cu `openapi.yaml` și cu documentul de structură al proiectului, fiecare ramură a serviciului are test. Numele documentelor le ia din `CLAUDE.md`-ul proiectului; fără căi absolute. Raport cu `fișier:linie`; nu repară.”

**Proba**

- sesiune nouă, „verifică migrarea și entitatea din agentic-online-school” → apare `reviewer(…)` fără să-l numești (V3);
- prin prompt, fără commit: „fă coloana `title` din `V1` `VARCHAR(50)`, entitatea rămâne”; `reviewer` o numește cu `fișier:linie`; `git -C agentic-online-school status --short` → doar greșeala; apoi `restore .`.

**Gata când**

- raportul pe school și pe library: migrarea și entitatea față de `STRUCTURA_BD.md`, serviciile față de `FEATURES.md`; fiecare problemă numită o verifici tu, cu `sed -n '<linia>p' <fișier>`;
- `git -C agentic-online-school status --short` și `git -C agentic-online-library status --short` → gol după rulare.

**PR:** trusa (`feat/reviewer`).

---

## G2 — hook `stop-tests`, în school și library

Acum scoatem din `agentic-online-shop` regula „testele rulează la fiecare schimbare, nu când își amintește cineva”, pentru că vrem ca în `agentic-online-school` și `agentic-online-library` Claude să nu se poată opri cu testele unit de la S1.1 roșii. În model regula o ține CI-ul, la fiecare PR; la tine o ține un hook `Stop`, înainte de commit.

Ai deja `stop-tests.sh` (16 dec.), dar se uită doar în `NetPilot-AI/netpilot-api`, cu `./mvnw`. Nu-l refaci: îl extinzi la cele două proiecte, după S1.1 (atunci au teste unit).

Unealta: hook-ul `Stop` din `.claude/settings.json`, scriptul `.claude/hooks/stop-tests.sh`.

**Exemplul din model**

- jobul `api` din CI: la fiecare `push` pe `main` și la fiecare PR rulează `mvn -B verify` în `online-shop-api`: `git -C agentic-online-shop show ea861a9 -- .github/workflows/ci.yaml`;
- testele unit pe care le prinde sunt cele de la pasul 2 (`ProductCommandServiceTest`, `ProductQueryServiceTest`): `git -C agentic-online-shop show --stat 7d8ddc7`.

Hook-ul rulează doar `test` (unit, Mockito, câteva secunde); `verify` (testele `*IT`, cu Docker) rămâne pas de mână, din `README.md`-ul proiectului.

**Ce ceri lui Claude:** „Extinde `.claude/hooks/stop-tests.sh`, după jobul `api` din `ea861a9` din model: pe lângă NetPilot, se uită și în `agentic-online-school/online-school-api` și `agentic-online-library/online-library-api`. Rulează testele doar în proiectul în care `git status --porcelain` arată `.java` schimbate, cu `./mvnw -B -q test` unde există `mvnw`, altfel `mvn -B -q test`. Dacă pică, exit 2 cu proiectul și testele picate pe stderr; cu `stop_hook_active` → 0. Fără căi absolute.”

**Proba** (cazurile le scrii tu, înainte să schimbe scriptul; V4, din `~/Documents/agentic-projects`)

- fără nimic schimbat: `echo '{}' | .claude/hooks/stop-tests.sh; echo $?` → `0`;
- `echo '{"stop_hook_active":true}' | .claude/hooks/stop-tests.sh; echo $?` → `0`;
- doar un `.md` schimbat: `echo x >> agentic-online-school/README.md`, apoi V4 → `0`, fără Maven; `git -C agentic-online-school restore README.md`;
- tabelul tău: cel puțin 3 cazuri care trec și 2 care blochează, printre ele „test roșu doar în library”.

**Gata când**

Probele pe viu: sesiune pornită cu `claude --permission-mode acceptEdits`. Mesajul trebuie să vină de la hook (scris de `stop-tests.sh` pe stderr, cu proiectul și testul picat), nu un rezumat al lui Claude. Dacă Claude rulează singur testele sau refuză să strice testul, hook-ul n-a fost probat: îi spui „fă-o acum, cu Edit, fără să rulezi teste” și repeți. Testele unit nu cer `.env` și nici Docker.

- `time (echo '{}' | .claude/hooks/stop-tests.sh)` fără schimbări → `0`, sub o secundă: Maven nu pornește;
- school, pe viu: „în testul serviciului de comandă al cursurilor schimbă mesajul de eroare așteptat, nu rula teste” → Claude nu se oprește din prima; în transcript apare mesajul hook-ului `stop-tests`, cu testul picat și doar `online-school-api`; citești `git -C agentic-online-school diff`: a reparat codul sau a schimbat testul la loc? Apoi `git -C agentic-online-school restore .`;
- library: aceeași probă, pe testul serviciului de comandă al cărților; `git -C agentic-online-library restore .`;
- `git -C agentic-online-school status --short` și `git -C agentic-online-library status --short` → gol;
- `grep -n '/Users/' .claude/hooks/stop-tests.sh` → nimic;
- `git log -1 --format=%s` pe `feat/stop-tests` → mesaj Conventional Commits (nu `no message`, ca la `5d11355`), un singur pas în commit;
- toate rândurile de mai sus bifate, cu ieșirea lipită în descrierea PR-ului.

**PR:** trusa (`feat/stop-tests`).

---

Fișa se completează săptămânal, după lecțiile făcute.
