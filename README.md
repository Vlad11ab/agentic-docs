# Curs agentic — Vlad

Înveți să lucrezi agentic: agentul scrie, tu ceri, verifici și decizi. Pașii sunt în `PASI.md`.

## Cum merge

1. **Uneltele le scoți din model.** `agentic-online-shop` e aplicația care are deja tehnologiile cursului, construite pas cu pas: fiecare pas e un commit pe care îl citești (`git -C agentic-online-shop show --stat <commit>`). Din exemplul potrivit ceri lui Claude unealta: skill, subagent, hook, workflow, plugin, MCP.
2. **Unealta o folosești în celelalte două proiecte:** întâi în `agentic-online-school`, apoi în `agentic-online-library`. O unealtă nefolosită nu e gata; dacă într-un proiect nu se poate încă, pasul spune de ce.
3. **Unealta descrie procesul; convențiile vin din proiect.** Ce e general intră în unealtă; pachetele, porturile, comenzile și regulile proprii rămân în `CLAUDE.md`-ul fiecărui proiect. Library cere, de exemplu, data doar dintr-un `Clock` injectat, school nu: aceeași unealtă, alte convenții.
4. **Agentul lucrează doar pe ce știi tu.** În `PASI.md` sunt doar pașii pe care îi poți face acum. Agentul nu aduce el o tehnologie nouă.
5. **Modelul nu se modifică.** Îl citești, nu scrii în el.

## Reguli de lucru

- Nu scrii cod de mână, nici în proiecte, nici în unelte. Dacă ceva e greșit, îi spui agentului ce și de ce.
- Cazurile de test le scrii tu. Cine scrie unealta nu o validează.
- „Gata când” îl rulezi tu. Raportul agentului nu e dovadă: îl compari cu `git log` și cu ce ai rulat.
- Un pas = o ramură + un PR în fiecare repo atins, îmbinat înainte de pasul următor. Și în trusă.
- Commit-uri: Conventional Commits, în engleză, fără atribuire.
- Fișa asta nu se dă agentului: stă în afara folderului de lucru, iar promptul îl scrii tu, cu cuvintele tale.
- Dacă o unealtă greșește, repari regula din ea, nu linia din cod, și repeți proba într-o sesiune nouă.

## Traseul

| Pas | Ce scoatem | De ce | Exemplul din model | Unde o folosești |
|---|---|---|---|---|
| lecția 1 | făcută pe 3 dec. (skills, agenți, permisiuni) și 16 dec. (agenți și hooks din `EXTRAGE-DIN-NETPILOT.pdf`) | primele unelte: `github`, `api-errors`, `cititor`, `verificator-erori`, `f1-check`, `revizor-f1`, `test-writer`, `guard-push`, `guard-commit`, `guard-env`, `compile-api`, `stop-tests` | — | trusa |
| start | harta trusei (`CLAUDE.md`) | Claude știe care e modelul și care sunt proiectele de construit | — | trusa |
| G1 | hooks `guard-secrets` (din `guard-env`), `guard-model` | Claude nu pune parole în cod, nu citește `.env`, nu scrie în model | `9642335` | school, library |
| S1.1 | skill `spring-endpoint` | F1 (entitate, repository, servicii + teste unit) cu aceiași pași ca în model | `dba80c1`, `7d8ddc7` | school, library |
| R1 | subagent `reviewer` | F1 verificat față de contract și de structura bazei, fără să scrie | `dba80c1`, `7d8ddc7`, `online-shop-docs/` | school, library |
| G2 | hook `stop-tests`, extins | Claude nu se oprește cu testele unit roșii | `ea861a9` (jobul `api` din CI), `7d8ddc7` | school, library |

## Pe disc

```
~/Documents/agentic-projects/   trusa = repo-ul agentic-projects; Claude pornește de aici
  CLAUDE.md  .gitignore  .gitattributes  .claude/
  agentic-online-shop/          modelul: de aici scoți uneltele; nu se modifică
  agentic-online-school/        de construit
  agentic-online-library/       de construit
  NetPilot-AI/                  proiectul tău final; nu intră în pașii cursului
~/Documents/agentic-docs/       fișele, în afara folderului de lucru
```

Fiecare proiect e repo separat (`git -C agentic-online-school …`); lista albă din `.gitignore` le ține în afara trusei.

## Mac

- Comenzile: în terminal (zsh), din `~/Documents/agentic-projects`, dacă pasul nu spune altfel.
- `mvn` în school și library (n-au `mvnw`). Docker Desktop pornit înainte de `mvn verify` și de `docker compose`.
- `.env` îl faci tu de mână (`cp .env.example .env`, apoi parolele) ÎNAINTE de primul `docker compose up`: MySQL fixează parolele la crearea volumului. După G1, Claude nu mai poate citi sau scrie `.env`.
- School și library: pașii de pornire sunt în `README.md`-ul fiecăruia. `application.yaml` n-are parolă implicită: `export DB_PASSWORD=<parola-bazei>` (cea din `.env`) înainte de `mvn spring-boot:run`, altfel aplicația nu pornește.

Fișa se completează săptămânal, după lecțiile făcute.
