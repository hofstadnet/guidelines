# Kodeagenter

Instruksjoner til kodeagenter skal virke uansett verktøy.

| Fil | Innhold | Leses av |
|---|---|---|
| `AGENTS.md` | Prosjektet, kommandoer og regler, med lenker til retningslinjene | Codex, GitHub Copilot, Cursor, Gemini CLI og flere |
| `CLAUDE.md` | Én linje: `@AGENTS.md` | Claude Code |
| `docs/guidelines/` | Regler som bare gjelder repoet | Mennesker og alle verktøy, via lenker i `AGENTS.md` |

Mal: [templates/AGENTS.md](templates/AGENTS.md).

## Regler

- `AGENTS.md` holdes kort: hva repoet er, de viktigste kommandoene og reglene som alltid gjelder. Detaljer står i
  retningslinjene den lenker til.
- Kunnskap legges ikke i verktøyspesifikke mapper (for eksempel `.claude/`, `.cursor/`). Slike mapper er lokale og
  står i `.gitignore`. Unntaket er en skill som deles i repoet (for eksempel `.claude/skills/<navn>/SKILL.md`): en
  framgangsmåte i vanlig Markdown som `AGENTS.md` lenker til, så alle verktøy kan lese den. Den lenker til
  retningslinjene i stedet for å gjenta dem.
- Nye oppgaver vurderes etter [task-review.md](task-review.md) før de bygges. Repoer med egne mål eller faste
  avgjørelser har dem i en slik skill eller i `docs/guidelines/`.
- Ingen andre filer i repoet bør hete `agents.md` med små bokstaver. Filsystemer som ikke skiller mellom store og små
  bokstaver (Windows, macOS), blander dem sammen med `AGENTS.md`.
- Agenter følger de samme reglene som mennesker: pull request, grønne sjekker, ingen hemmeligheter, og dokumentasjon
  oppdatert i samme endring.
- Det en agent lærer som neste økt trenger (oppsett for testene, fallgruver, hvordan en feil i drift ble funnet),
  legges i repoets skill, `docs/` eller `AGENTS.md` i samme pull request som rettingen, ikke bare i agentens eget
  minne. Det som gjelder flere repoer, legges her.
- Agenter får ikke tilgang til produksjon utover det arbeidsflytene gir. Endringer i infrastruktur går via plan og
  godkjent apply.
