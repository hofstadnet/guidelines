# Vurdering av oppgaver

Slik vurderes en ny oppgave, feil, idé eller et funn før noe bygges: fra flere perspektiver som utfordrer hverandre,
fram til én anbefaling. Eieren skal slippe å avgjøre faglige detaljer, og skal kunne se hvorfor det ble som det ble.

## Hvor grundig

Risikoen avgjør, ikke bare størrelsen.

| Nivå | Gjelder | Vurdering |
|---|---|---|
| Liten | Kan angres med én revert, og rører ikke noe følsomt | Noen linjer: problemet, det viktigste motargumentet og anbefalingen |
| Vanlig | Flere filer eller lag, eller synlig for brukerne | Alle perspektivene, og én runde der de utfordrer hverandre |
| Følsom | Innlogging, tilgang, personopplysninger, datamodell, sletting, infrastruktur, arbeidsflyter eller nye tredjeparter | Som vanlig, og i tillegg en uavhengig gjennomgang av noen som får koden og spørsmålet, men ikke konklusjonen |

## 1. Avklar oppgaven

- [ ] Problemet står i én setning: hvem det gjelder, og hva som er galt eller mangler. Et forslag til løsning gjøres om
      til problemet det skal løse.
- [ ] Påstanden er kontrollert mot koden, loggene eller tjenesten slik den er. Et funn som ikke kan gjenskapes, er en
      hypotese og merkes slik.
- [ ] Det dokumentasjonen sier om drift, er sammenlignet med det som faktisk skjer (tidspunktene for kjøringer, loggen fra
      bygget, svaret fra tjenesten). En innstilling som ser riktig ut i koden, kan være uten virkning.
- [ ] Målet er det som står i repoet. Er det uklart eller nytt, bekreftes det med eieren før oppgaver prioriteres etter
      det.
- [ ] Åpne issues, pull requests, tidligere gjennomganger og beslutningsnotater er sjekket. Er oppgaven løst, avvist
      eller utsatt før, må det være noe nytt for å ta den opp igjen.
- [ ] Det er klart hvilket repo oppgaven hører hjemme i. Rører den flere, står rekkefølgen.
- [ ] En sårbarhet som ikke er rettet, beskrives bare i en privat kanal (for eksempel et utkast til security advisory),
      aldri i en offentlig issue, pull request, commit-melding eller et branch-navn.

## 2. Perspektivene

Hvert perspektiv svarer kort på fire ting: hva det krever, hva det frykter, hva det foreslår, og om svaret er **ja**,
**ja, hvis** eller **nei**. Et svar viser til noe som er sjekket (fil, måling, kilde). Det som er antatt, merkes som
antatt.

| Perspektiv | Spør |
|---|---|
| Formål og data | Bringer dette løsningen nærmere målet sitt? Blir dataene flere, riktigere eller mulige å regne om? Tas originalen vare på? |
| Bruker og UX | Hvem merker forskjellen, på hvilken enhet, og hvor ofte? Blir det færre steg? Følger det [accessibility-ux.md](accessibility-ux.md)? |
| Sikkerhet | Hva kan en utenforstående, en innlogget bruker og en kompromittert avhengighet gjøre med dette? Følger det [web-security.md](web-security.md)? |
| Personvern og tredjeparter | Hvem handler dataene om, vet de om det, og har de sagt ja? Tillater vilkårene til kilden bruken? Kan dataene slettes? |
| Arkitektur og drift | Følger det prinsippene i [architecture.md](architecture.md)? Hva koster det i drift, ytelse og penger om et år? Hva skjer når det feiler? |
| Leveranse | Kan det testes, rulles ut i små steg og rulles tilbake? Følger det [github-security.md](github-security.md) og [testing.md](testing.md)? |
| Motstemmen | Hva skjer hvis ingenting gjøres? Finnes det en enklere løsning? Hva er det sterkeste argumentet mot det de andre er enige om? |

Et perspektiv uten noe å si, sier det med én linje. Enighet i første runde er et tegn på at spørsmålene var for snille:
motstemmen svarer alltid.

## 3. La dem utfordre hverandre

1. Finn punktene der to perspektiver trekker i hver sin retning, og skriv hvert som ett spørsmål.
2. Hvert perspektiv svarer på den sterkeste innvendingen mot seg selv, og kan endre svaret sitt.
3. Let først etter en løsning som gir begge det viktigste: mindre omfang, bare for noen brukere, samlede tall i stedet
   for rådata, samtykke, tidsbegrensning eller et trinn som kan angres.
4. Finnes den ikke, avgjør rekkefølgen under. Skriv avgjørelsen, grunnen, og hva som ville endret den.

Rekkefølgen, når repoet ikke har sin egen:

1. Ingen kjente sårbarheter, ingen data på avveie og ingen tapte data.
2. Målet til løsningen.
3. Brukeropplevelsen.
4. Lav drift og lav kostnad.

Punkt 1 er et krav, ikke en vekt. En stor gevinst veier ikke opp for en kjent sårbarhet eller for personopplysninger
uten grunnlag. Forslaget endres til kravet er oppfylt, eller forkastes med et alternativ. Motsatt er en teoretisk risiko
uten et realistisk misbruk ikke nok til å stoppe en forbedring: sikkerhet må også begrunnes.

## 4. Anbefal

Vurderingen ender i ett av fire svar:

| Svar | Når |
|---|---|
| **Gjør nå** | Gevinsten er klar, og kravene er oppfylt |
| **Gjør senere** | Riktig, men venter på noe. Det står hva, så oppgaven kan tas opp igjen uten ny vurdering |
| **Gjør ikke** | Med grunnen, og alternativet hvis det finnes |
| **Eieren velger** | Bare for kostnad, noe som ikke kan angres, eller hvem som får se hva. Med én anbefaling |

Prioriteten følger av konsekvens og innsats:

| Prioritet | Betyr |
|---|---|
| P1 | Sårbarhet som kan utnyttes, data som går tapt, eller noe som er nede. Går foran alt annet |
| P2 | Tydelig gevinst for målet eller mange brukere, eller en risiko som vokser |
| P3 | Nyttig forbedring uten hast |
| P4 | Idé som trenger mer grunnlag |

Innsats er S (under en dag), M (noen dager) eller L (en uke eller mer). Ved lik prioritet går det som låser opp andre
oppgaver først, deretter det med minst innsats. En L deles i steg som hver gir verdi alene.

Vurderes flere funn samlet, slås de som har samme årsak sammen til én oppgave, og hver oppgave får én ansvarlig. Et
funn som godtas uten tiltak, står med grunnen, så det ikke meldes på nytt.

## 5. Gjennomfør og lær

- [ ] Pull request etter reglene i repoet, med avgjørelsene der perspektivene var uenige, i beskrivelsen.
- [ ] Valg som binder for lengre tid, har et beslutningsnotat (se [architecture.md](architecture.md#beskrivelse)).
- [ ] Etter utrulling er det kontrollert at problemet fra steg 1 er borte i drift, ikke bare at sjekkene er grønne.
- [ ] En avgjørelse som vil komme opp igjen, legges i reglene til repoet, så den ikke diskuteres på nytt.

## Mal

```markdown
**Oppgave:** problemet i én setning. Repo. Nivå (liten, vanlig, følsom).
**Kontrollert:** hva som er sjekket, og hva som er antatt.

| Perspektiv | Svar | Viktigste krav eller innvending |
|---|---|---|

**Uenighet:** spørsmålet → avgjørelsen, fordi … Endres hvis …
**Anbefaling:** Gjør nå / senere / ikke / eieren velger. Prioritet og innsats.
**Plan:** steg, tester, dokumenter, tilbakerulling. Utenfor: …
```
