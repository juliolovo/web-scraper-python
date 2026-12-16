# Agent Instructions

Before changing this repository, read `README.md` and follow the documented project workflow.

When a change affects setup, dependencies, commands, scraper behavior, output schema, generated artifacts, supported brands, or fallback strategy, verify whether `README.md` must be updated. If it must be updated, update it in the same change and mention that in the final response.

Use the project-local virtual environment only:

- Create it at `.venv`.
- Run project commands with `.\.venv\Scripts\python.exe`.
- Do not use global Python environments or virtual environments outside this repository for validation.

Scraper output should preserve a clean common product envelope. Do not duplicate raw scraped payloads in product output; put inspection details, source URLs, and asset provenance in `logs-execution/{brand}-log-execution.json`. Keep extracting in this priority order:

1. APIs or structured data discovered from HTML with BeautifulSoup.
2. Static HTML with BeautifulSoup.
3. Playwright-rendered DOM only when the previous sources do not expose the needed data.
## Fase del proyecto

**Fase: `pre-production`**. Solo cambia por orden del dueño, en un PR que edita esta línea.

La fase fija el tamaño de cada PR:

- `ui-prototype` y `functional-prototype`: un solo PR por fase; los ajustes entran en ese PR mientras siga abierto.
- `pre-production`: un PR por work item o función, con la revisión completa y CI. Aquí se alcanza el MVP.
- `production`: PR pequeños, de un cambio cada uno, con CI en verde, migraciones compatibles y plan de rollback.

La IA abre el PR **listo para revisión**, ya revisado por una IA independiente, y **nunca lo aprueba ni lo
integra**: ni `gh pr merge` (squash, rebase ni auto-merge), ni `gh pr review --approve`, ni desde la API o la
web. La aprobación y el squash son siempre de una persona.

---

## Output And Execution Logs

- Read `README.md` before changing scraper behavior.
- Clean product output goes in `output/data/{brand}/{brand}.json`.
- Execution traces go in `logs-execution/{brand}-log-execution.json` and are
  overwritten on every run.
- Use `assets.images`, `assets.documents`, `assets.video`, and `assets.links` in
  execution logs. Do not write `assets.media`.
- Download images only unless the user explicitly asks to download videos,
  documents, or external link targets.
