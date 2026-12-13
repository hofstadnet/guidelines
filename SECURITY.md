# Sikkerhet

## Rapportere et sikkerhetsproblem

Ikke opprett en offentlig issue. Bruk **Report a vulnerability** under fanen **Security** i dette repoet, så bare
vedlikeholderne ser rapporten. Beskriv hva du fant, hvordan det kan gjenskapes, og hva det påvirker. Vi svarer så
fort vi kan, men dette er et frivillig klubbprosjekt.

Rapporten kan skrives på norsk eller engelsk.

## Dette er på plass

- Alle endringer på `main` går via pull request (regelsettet «Main protection»). Force push og sletting av `main` er
  blokkert.
- Påkrevde sjekker: `dependency-review` (ingen avhengigheter med kjente sårbarheter) og `workflow-security` (zizmor),
  pluss kodeskanning med CodeQL (high eller høyere stopper merge).
- Actions er låst til commit-SHA og oppdateres månedlig av Dependabot, med en ventetid på 7 dager (30 for
  hovedversjoner). Patch- og minor-oppdateringer av Actions merges automatisk når alle påkrevde sjekker er grønne
  (`dependabot-automerge.yml`). Andre oppdateringer merges for hånd.
- Arbeidsflyter har bare lesetilgang som standard, og jobber ber om mer bare når de trenger det.
  `persist-credentials: false` på hver checkout.
- Ingen arbeidsflyt bruker `pull_request_target`, som GitHub blokkerer i offentlige repoer. Automatisk merge av
  Dependabot kjører på `pull_request` ([github-security.md](github-security.md#automatisk-merge)).
- Dette repoet har ingen hemmeligheter. Repoer som trenger hemmeligheter, har dem som GitHub-secrets, aldri i koden.
  Tokens som kan endre produksjon, ligger i miljøer som bare tillater `main`. `.gitignore` blokkerer `.env` og
  nøkkelfiler.
- Secret scanning med push protection, Dependabot-varsler og sikkerhetsoppdateringer er slått på.

<!-- Beskriv det som er spesielt for dette repoet: hva som publiseres, hvor, med hvilke nøkler. -->
