# Observabilitet

Logger, målinger og sporing følger [OpenTelemetry](https://opentelemetry.io/) (OTel) så langt plattformen og
personvernet tillater det. Navnene er standarden, slik at dataene kan sendes videre med OTLP eller leses av vanlige
verktøy uten ny kode. Lagringen er et eget valg i hvert repo og står som en beslutning der.

## Navn

- [ ] Felt i logger og navn på målinger følger
      [de semantiske konvensjonene](https://opentelemetry.io/docs/specs/semconv/) når det finnes et navn for det:
      `service.name`, `http.route`, `http.response.status_code`, `http.server.request.duration`, `error.type`,
      `db.system.name` og lignende.
- [ ] Det som ikke har et navn i konvensjonene, får et eget prefiks for organisasjonen (for eksempel
      `<org>.job.id`), ikke et navn som kan forveksles med et OTel-navn.
- [ ] Enheter er SI som i konvensjonene: varighet i sekunder i navnet og målingen, størrelse i byte. Et sammendrag kan
      bruke millisekunder hvis feltet sier det (`*_ms`) og koblingen til OTel-navnet er beskrevet.
- [ ] `service.name` er det samme navnet overalt: i loggene, i sammendrag til andre tjenester og i navnet på
      tjenesten hos plattformen.

## Logger

- [ ] Én linje per hendelse, som strukturert JSON med `event.name`, `severity_text` (`DEBUG`, `INFO`, `WARN`,
      `ERROR`) og `service.name`. Feil har `error.type`.
- [ ] Har plattformen en `trace_id` for kallet, ligger den i loggen, så logg og sporing kan kobles.
- [ ] Aldri IP, nettleserinfo, adressen med spørrestreng, innhold fra forespørselen, tokens eller e-post. `http.route`
      er ruten (`/api/items/{id}`), ikke adressen som ble brukt.

## Målinger

- [ ] Hver tjeneste har de fire gylne signalene: svartid, trafikk, feil og metning (bruk mot grensene i planen).
- [ ] Mål for tjenesten (SLO) med feilbudsjett står i repoet. Varsel går på det som merkes av brukerne og på hvor fort
      budsjettet brukes, ikke på hver enkelt feil.
- [ ] Planlagte jobber meldes når de ikke har gått, ikke bare når de feiler. Planleggere kan hoppe over kjøringer uten
      å si fra, så kontrollen ser på tiden siden siste vellykkede kjøring.
- [ ] Kan ikke plattformen sende målinger med OTLP, samles de per dag eller time uten bruker og adresse, med navn som
      kan kobles entydig til OTel-navnene. Koblingen står i dokumentasjonen.

## Sporing

- [ ] Sporing mellom egne tjenester bruker [W3C Trace Context](https://www.w3.org/TR/trace-context/) (`traceparent`).
- [ ] Nettleseren sender en ny, tilfeldig `traceparent` på hvert kall til API-et, så brukerens opplevelse kan følges
      gjennom tjenestene. ID-en følger handlingen, ikke personen: den lagres ikke i nettleseren og kobles aldri til
      bruker, IP eller nettleserinfo.
- [ ] Ved feil viser siden en kort feilkode (de første tegnene av trace-id-en), som driften kan slå opp i loggene.
- [ ] Sporingen slås bare på når plattformen kan holde IP, nettleserinfo og spørrestrenger utenfor, eller når den
      bare gjelder kall der det ikke finnes slike data. Ellers står den av, og grunnen står i beslutningen.
- [ ] Utvalg (sampling) settes så volumet holder seg innenfor det planen har med.

## Eksport

- [ ] Data sendes ikke til en ny mottaker uten en beslutning i repoet, oppdatert personvernside og eierens ja.
- [ ] Overvåkingen av at sidene svarer, kjører også et sted som ikke er avhengig av plattformen sidene kjører på.

## Gjennomgang

- [ ] Nye logger og målinger bruker OTel-navnene over.
- [ ] Ingen persondata i logger, målinger eller sporing.
- [ ] Endringer i det som lagres eller sendes ut, er beskrevet i beslutningen og på personvernsiden.
