# Curs agentic — Vlad

Înveți să lucrezi agentic: agentul scrie, tu ceri, verifici și decizi. Pașii sunt în `PASI.md`.

## Cum merge

1. **Uneltele le scoți din model.** `agentic-online-shop` e aplicația care are deja tehnologiile cursului, construite pas cu pas: fiecare pas e un commit pe care îl citești (`git -C agentic-online-shop show --stat <commit>`). Din exemplul potrivit ceri lui Claude unealta: skill, subagent, hook, workflow, plugin, MCP.
2. **Unealta o aplici în celelalte proiecte:** întâi în `NetPilot-AI`, apoi în `agentic-online-school` și `agentic-online-library`. O unealtă neaplicată nu e gata; dacă într-un proiect nu se poate încă, pasul spune de ce.
3. **Unealta descrie procesul; convențiile vin din proiect.** Ce e general intră în unealtă; pachetele, forma erorilor, testele și versiunile rămân în `CLAUDE.md`-ul fiecărui proiect. Modelul are `ProblemDetail` și Flyway de la primul feature; NetPilot are `ApiErrorResponse` și tabelele făcute de Hibernate până la F6: aceeași unealtă, alte convenții.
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

| Pas | Ce faci | Unealta care iese | Extrasă din (model) | Aplicată în |
|---|---|---|---|---|
| lecția 1 | făcută pe 3 dec.: skills, agenți, permisiuni (`SKILLS-AGENTI-AZI.pdf`, `EXTRAGE-DIN-NETPILOT.pdf`) | `github`, `api-errors`, `cititor`, `verificator-erori` | — | trusa, `NetPilot-AI` |
| start | aduci trusa la forma cursului | harta `CLAUDE.md` | — | trusa |
| G1 | gărzile | hooks `guard-model`, `guard-secrets` | `9642335` | model, school, library, `NetPilot-AI` |
| S1.1 | F1 partea 1: entitate, repository, servicii + teste unit | skill `spring-endpoint` | `dba80c1`, `7d8ddc7` | `NetPilot-AI`, school, library |
| R1 | verifici F1 față de contract | subagent `reviewer` | `dba80c1`, `7d8ddc7`, `online-shop-docs/` | `NetPilot-AI`, school, library |
| F1 | F1 din planul tău, partea de cod | — | — | `NetPilot-AI` |

## Pe disc

```
~/Documents/agentic-projects/   trusa = repo-ul agentic-projects; Claude pornește de aici
  CLAUDE.md  .gitignore  .gitattributes  .claude/
  agentic-online-shop/          modelul: de aici scoți uneltele; nu se modifică
  agentic-online-school/        de construit
  agentic-online-library/       de construit
  NetPilot-AI/                  proiectul tău: aici aplici întâi uneltele
~/Documents/agentic-docs/       fișele, în afara folderului de lucru
```

Fiecare proiect e repo separat (`git -C agentic-online-school …`); lista albă din `.gitignore` le ține în afara trusei.

## Mac

- Comenzile: în terminal (zsh), din `~/Documents/agentic-projects`, dacă pasul nu spune altfel.
- `mvn` în school și library (n-au `mvnw`); în `NetPilot-AI`, `./mvnw`, ca până acum. Docker Desktop pornit înainte de `mvn verify` și de `docker compose`.
- `.env` îl completezi ÎNAINTE de primul `docker compose up`: MySQL fixează parolele la crearea volumului.
- School și library: pașii de pornire sunt în `README.md`-ul fiecăruia. `application.yaml` n-are parolă implicită: `export DB_PASSWORD=<parola-bazei>` (cea din `.env`) înainte de `mvn spring-boot:run`, altfel aplicația nu pornește.

Fișa se completează săptămânal, după lecțiile făcute.
