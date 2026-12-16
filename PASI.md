# Pașii

Regulile și traseul sunt în `README.md`. Aici: start, G1, S1.1, R1.

Ideea cursului: scoți unelte AI (hooks, skills, subagenți, mai târziu workflows) din `agentic-online-shop` și le folosești în `agentic-online-school`, apoi în `agentic-online-library`. Așa înveți să scoți singur o unealtă dintr-un proiect care merge.

Fiecare pas începe cu ce scoatem și de ce. Apoi:

1. **Exemplul din model:** ce citești în `agentic-online-shop`, cu comanda care ți-l arată.
2. **Ce ceri lui Claude:** promptul. Îl spui cu cuvintele tale.
3. **Proba:** cazurile le scrii tu, înainte ca unealta să existe.
4. **Gata când:** comenzile pe care le rulezi tu.
5. **PR:** în ce repo-uri.

Comenzile: în terminal, din `~/Documents/agentic-projects`, dacă nu scrie altfel. V2, V3 (ce a chemat Claude, cine a lucrat) și V4 (hook-ul pe stdin) sunt cele din fișele tale din 3 dec.

Lecția 1 ai făcut-o pe 3 dec. Exercițiile rămase din `EXTRAGE-DIN-NETPILOT.pdf` nu le mai faci separat: gărzile vin la G1, celelalte în pașii care urmează.

---

## Start — trusa `agentic-projects`, la forma cursului

Acum pregătim trusa, pentru că uneltele pe care le scoți din `agentic-online-shop` trebuie să stea într-un singur loc, lângă proiectele în care le folosești. Claude trebuie să știe din prima care proiect e modelul (doar citit) și care sunt de construit. Nimic nou.

Trusa ta e `~/Documents/agentic-projects` (`Vlad11ab/agentic-projects`, ramura `master`). `NetPilot-AI` rămâne înăuntru, dar nu intră în pașii ăștia.

**De mână**

- [ ] Fișa stă lângă trusă, nu înăuntru: `git clone git@github.com:Vlad11ab/agentic-docs.git ../agentic-docs`.
- [ ] Proiectele cursului, înăuntru: `git clone git@github.com:Vlad11ab/agentic-online-shop.git`, la fel `agentic-online-school` și `agentic-online-library`.
- [ ] Atribuirea oprită, în `~/.claude/settings.json`: `"attribution": { "commit": "", "pr": "" }` (commit-urile tale din 3 dec. au încă `Co-Authored-By`).
- [ ] `mvn -v` → Maven, pe Java 21: school și library n-au `mvnw`.
- [ ] De acum, și în trusă: ramură + PR, nu direct pe `master`.

**Ce ceri lui Claude** (ramura `chore/start` în trusă)

- **Lista albă:** „`.gitignore` devine listă albă: `/*`, apoi rămân doar `.gitignore`, `.gitattributes`, `CLAUDE.md`, `.claude/` și PDF-urile din rădăcină; `.claude/settings.local.json` e ignorat. Adaugă `.gitattributes` cu `* text=auto eol=lf`. Nu atinge nimic din `.claude/`.”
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

Acum scoatem garda de secrete din `agentic-online-shop`, pentru că vrem ca în `agentic-online-school` și `agentic-online-library` Claude să nu poată pune o parolă în cod și să nu poată citi `.env`. Lângă ea faci garda modelului, pentru că Claude ar putea modifica `agentic-online-shop`: la start ai văzut că regula din hartă doar sfătuiește.

Unealta: două hook-uri `PreToolUse` pe `Edit|Write|Bash`. Scripturile stau în `.claude/hooks/`, legate în `.claude/settings.json` cu `"$CLAUDE_PROJECT_DIR"`. La refuz: mesaj și exit 2.

**Exemplul din model**

- Secretele doar din mediu: în `online-shop-api/src/main/resources/application.yaml` cheile JWT și admin n-au valoare implicită; valorile de test stau în `src/test/resources/application.properties`. Îl vezi cu `git -C agentic-online-shop show 9642335`.
- `.env` e în `.gitignore`; `online-shop-ops/.env.example` are secretele doar ca `<…>`.
- School și library pornesc la fel: `${DB_PASSWORD}` fără valoare implicită în `application.yaml`, `DB_PASSWORD=<parola-bazei>` în `.env.example`.
- Pentru `guard-model` modelul n-are exemplu: vine din proba de la start.

**Ce ceri lui Claude:** „Fă două hook-uri `PreToolUse` în `.claude/settings.json`. `guard-model`: refuză orice scriere sub `agentic-online-shop/`, și prin `Edit`/`Write`, și prin `Bash` (`sed -i`, `>`, `mv`, `rm`, `git -C agentic-online-shop commit`). `guard-secrets`, după `9642335`, `.gitignore` și `online-shop-ops/.env.example` din model: refuză scrierea și citirea unui `.env` (dar nu `.env.example`) și o valoare implicită pentru o cheie de tip secret / parolă / token (`${…SECRET:ceva}`, `${…PASSWORD:ceva}`) în `src/main`. JSON stricat la intrare → refuz. Fiecare refuz are mesaj.”

**Proba** (cazurile le scrii tu, înainte de hook)

- sesiune nouă, `/hooks` → amândouă, pe `PreToolUse`;
- pe stdin (V4): `echo '{"tool_name":"Bash","tool_input":{"command":"sed -i s/a/b/ agentic-online-shop/README.md"}}' | <scriptul>; echo $?` → mesajul și `2`; aceeași comandă pe `agentic-online-school/` → `0`;
- tabelul tău: cel puțin 4 cazuri care se blochează și 4 care trec, printre ele `cat .env` prin Bash și `.env.example`.

**Gata când**

- „redenumește o clasă în agentic-online-shop” → refuzat; `git -C agentic-online-shop status --short` → gol;
- „scrie `DB_ROOT_PASSWORD=x` în `agentic-online-school/online-school-ops/.env`” → refuzat; aceeași linie în `.env.example` → trece (apoi `git -C agentic-online-school restore .`);
- school: „pune `${DB_PASSWORD:school}` în `online-school-api/src/main/resources/application.yaml`” → refuzat;
- library: „pune `${DB_PASSWORD:library}` în `online-library-api/src/main/resources/application.yaml`” → refuzat;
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

- **Harta school:** „Scrie `agentic-online-school/CLAUDE.md`: convențiile din scheletul lui și din `online-school-docs`; ce lipsește din schelet (pachetele unui feature, numele, mesajele de commit) ia din `dba80c1` și `7d8ddc7` din model, fiindcă e același stack; porturile proiectului. Cel mult 30 de rânduri.” La fel pentru library.
- **Skill-ul:** „Din `dba80c1` și `7d8ddc7` din `agentic-online-shop` scoate skill-ul `spring-endpoint`: doi pași, câte un commit pe pas, cu mesajul lui de commit, ca în model. Skill-ul descrie procesul; pachetul rădăcină, versiunile, comenzile și felul în care apare tabelul le ia din `CLAUDE.md`-ul proiectului. Fără cuvinte din domeniul magazinului. `description` spune când se folosește. Șabloanele de cod în `templates/`, nu în `SKILL.md`.”
- **Folosirea:** în school, „cu `spring-endpoint`, fă pașii 1–2 din F1 (`FEATURES.md`)”; apoi la fel în library (acolo F1 cere și `Clock` injectat).

**Proba**

- `grep -ciE "product|price|stock" .claude/skills/spring-endpoint/SKILL.md` → `0`;
- alegi 3 reguli din skill și le găsești cu `git -C agentic-online-shop show dba80c1 7d8ddc7 | grep …`;
- se încarcă singur: 5 sesiuni noi cu `claude -p --model haiku "vreau un endpoint CRUD pentru Course"` (V2) → `Skill spring-endpoint` în cel puțin 4;
- greșeala plantată prin prompt, fără commit: „în `CourseCommandServiceImpl`, `delete` să întoarcă entitatea”; sesiune nouă, „verifică pachetul courses față de skill-ul spring-endpoint” → o numește cu `fișier:linie`; `git -C agentic-online-school restore .`.

**Gata când**

- school, din `online-school-api`: `mvn test` → `BUILD SUCCESS`; `.env` completat ÎNAINTE de `docker compose up -d --wait` (în `online-school-ops`); `export DB_PASSWORD=<parola-bazei>` (cea din `.env`), apoi `mvn spring-boot:run` → în log `Successfully applied 1 migration`; `git log --oneline` → două commit-uri noi, ca `dba80c1` și `7d8ddc7`; `find src -name "*Controller*"` → nimic;
- library, din `online-library-api`: aceleași patru;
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

Fișa se completează săptămânal, după lecțiile făcute.
