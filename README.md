# code-server-custom

`lscr.io/linuxserver/code-server:latest` plus de tools om T-Tool lokaal te testen en
uit te brengen: python3 (pip, venv), subversion, gh, less, pandoc en in de
systeem-Python pyte, vermin, flake8 en coverage (dekkingsmeting van de T-Tool-testflow).
Voor de website van OBD Chotkan ook Node.js 24 LTS en de systeembibliotheken van Playwright
met Chromium; de browser zelf installeer je één keer met `npx playwright install chromium`
(komt in `~/.cache/ms-playwright` op `/config`).
GitHub Actions bouwt het image bij elke push en elke zondagnacht (22:23 UTC; dan komen
nieuwe versies van code-server, codex en agy mee) en zet het op
`ghcr.io/rakeshchotkan/code-server-custom:latest`.

Portainer: zet `image: ghcr.io/rakeshchotkan/code-server-custom:latest` en werk de stack
bij met "Re-pull image" aan. Zet `PUID`/`PGID` op de eigenaar van de gekoppelde mappen.

**Elke maandag om 05:00 automatisch bijgewerkt** door de dienst `onderhoud-code-server` in
de stack `t-tool-onderhoud` (repo t-tool-runner, `onderhoud.yml`). Die haalt eerst het image
binnen en rolt de stack `code-server` alleen opnieuw uit als het image nieuwer is en
niemand bezig is: er mag in de laatste 10 minuten geen transcript van Claude Code
(`~/.claude/projects`) of Codex (`~/.codex/sessions`) gewijzigd zijn. Anders probeert hij
het elke 10 minuten opnieuw, tot 08:00; daarna slaat hij die week over. Lopende sessies
worden bij het uitrollen afgebroken. Logboek: `docker logs code-server-onderhoud`.

## Gemini (Antigravity CLI)

Het image bevat ook de Antigravity CLI (`agy`), de opvolger van de Gemini CLI, en het
script `gemini-review` (Python, alleen de standaardbibliotheek). Daarmee laat Claude Code
Gemini code reviewen of een voorstel beoordelen, op het Google AI Pro-abonnement (geen
API-key nodig).

- Eén keer inloggen: start `agy` in een terminal, open de getoonde URL, log in met het
  Google-account met Google AI Pro en plak de code terug. De sessie staat in `~/.gemini`
  (op `/config`) en blijft dus bewaard bij een nieuw image.
- **Alleen lezen.** Gemini krijgt alle code in de prompt en draait in plan-modus (niet
  samen met `--disable-slash-commands`, want dan doet plan-modus niets). Voor het geval
  Gemini toch een opdracht wil uitvoeren, staan in `~/.gemini/antigravity-cli/settings.json`
  alleen leesopdrachten toegestaan; in print-modus wordt al het andere geweigerd:

  ```json
  "permissions": { "allow": [ "read_file(/ai/workspace)", "command(git diff)",
    "command(git log)", "command(git show)", "command(git status)", "command(git ls-files)",
    "command(git grep)", "command(git blame)", "command(cat)", "command(head)",
    "command(tail)", "command(ls)", "command(grep)", "command(wc)", "command(nl)",
    "command(sed -n)" ] }
  ```

| Opdracht | Wat |
| --- | --- |
| `gemini-review` | de niet-gecommitte wijzigingen, ook nieuwe bestanden |
| `gemini-review main...HEAD -- src tests` | een ander bereik (alle `git diff`-argumenten) |
| `gemini-review --alles` | de hele codebase, in delen van ~110 KB, plus een ronde over de samenhang tussen modules |
| `gemini-review --advies voorstel.md [bestanden]` | een second opinion op een voorstel, met de genoemde bestanden en een kaart van de hele codebase als context; Gemini mag losse bestanden lezen |
| `gemini-review --samenvoegen Gemini=a.json Claude=b.json` | bevindingen uit meer bronnen samenvoegen tot één rapport; dubbele punten worden herkend (zelfde bestand, regels dicht bij elkaar) en krijgen alle bronnen en de hoogste ernst |
| `--droog` | toont de aanroepen en hun grootte, zonder iets te versturen |
| `--opnieuw` | de cache niet gebruiken; `--parallel N` (standaard 2) |

- **Rapport** in `.git/gemini-review/<tijd>-<soort>/`: `rapport.md` (gesorteerd op ernst,
  met `bestand:regel`, soort en voorstel), `bevindingen.json` en per aanroep de ruwe JSON.
  Gemini antwoordt in een vast JSON-schema, zodat het samenvoegen betrouwbaar is.
- **Zuinig met tokens.** Elke aanroep kost ~13.000 tokens vaste overhead, dus zo groot
  mogelijke delen (de grens is één argument van 128 KB); volledige bestanden met
  regelnummers in plaats van een diff tegen een lege boom; geen tools; hooguit 15
  bevindingen per deel. Bij `--alles` gaan alleen de bestanden mee die sinds de vorige
  keer veranderd zijn; de bevindingen van de andere komen uit de cache per bestand
  (`.git/gemini-review/cache/bestanden`; de sleutel bevat het pad, de inhoud, het model en
  de prompt). Na één gewijzigd bestand kost een volledige review dus één aanroep plus de
  samenhangronde.
- **Kaart van de code** (samenhangronde en `--advies`): per bestand de lokale imports en de
  functies en klassen met parameters en regelnummer, voor Python, TypeScript/JavaScript (met
  `"use client"`/`"use server"` en doorgegeven exports) en shell, plus de tabellen en functies
  die SQL-migraties aanmaken. Past de kaart niet in de prompt, dan wordt hij stap voor stap kleiner
  (zonder SQL, zonder parameters, zonder imports, alleen namen, afgekapt). Zonder kaart (een taal
  die het script niet kent) slaat `--alles` de samenhangronde over. Gemini mag bestanden uit de
  kaart lezen met het volledige pad, nooit iets in `.git`.
- **Per repository** een bestand `.gemini-review` met de paden voor `--alles`, een korte
  beschrijving van het project (gaat mee in elke aanroep: kort houden) en het bestand met de
  afspraken (gaat mee in de samenhangronde en bij `--advies`; meer bestanden mag, gescheiden
  door spaties, bijvoorbeeld een `CLAUDE.md` per submap):

  ```ini
  [review]
  paden = src tests scripts
  context = Korte beschrijving en de belangrijkste regels van het project.
  afspraken = CLAUDE.md
  ```
- **Model:** standaard `gemini-4-hydrogen-high`; een ander met `GEMINI_REVIEW_MODEL=<slug>`
  (lijst: `agy models`). Welke modellen er zijn, bepaalt de server per abonnement: met
  Google AI Pro horen daar ook Gemini 4 Argon en Claude 5.5 bij. Staan die er niet, dan ziet
  de CLI het account niet als AI Pro.
- **Geen GitHub-toegang nodig.** Gemini leest de werkmap zelf (altijd actueel, ook
  niet-gecommitte wijzigingen). Via GitHub lezen zou geen tokens besparen: alles wat Gemini
  leest telt mee, en zelf lezen is duurder dan meegeven in de prompt.
- **Te lang antwoord** ("output token limit"): de tweede poging vraagt om hooguit 8 punten.
- **Exitcodes:** 0 gelukt, 1 een deel mislukt (staat in het rapport), 2 verkeerde aanroep,
  3 niet ingelogd of quotum op (stopt meteen, ook de lopende aanroepen). Een korte
  snelheidslimiet ("rate limit", 429) is geen quotum op: dan wacht het script zo lang als de
  melding zegt (standaard 60 s, hooguit 5 minuten) en probeert het één keer opnieuw.
- Quotum bekijken: `agy -p "/usage"`.

## ChatGPT (Codex CLI)

Het image bevat ook de Codex CLI van OpenAI (`codex`, uit npm). Daarmee doet ChatGPT
hetzelfde werk als Gemini, op het ChatGPT Plus-abonnement (geen API-sleutel nodig).

- Eén keer inloggen: `codex login --device-auth` in een terminal, open de getoonde URL, log
  in met het ChatGPT-account en vul de code in. De login staat in `~/.codex` (op `/config`)
  en blijft dus bewaard bij een nieuw image. Controleren: `codex login status`.
- **`chatgpt-review`** (een link naar `gemini-review`, of `gemini-review --chatgpt`) kent
  precies dezelfde opdrachten en opties als hierboven. Het rapport staat ook in
  `.git/gemini-review/`; de cache is apart per model.
- **Alleen lezen.** `codex exec` draait met `--sandbox read-only` en `--ephemeral` (er
  blijft geen sessie bewaard); de prompt gaat via stdin. Het antwoord volgt hetzelfde
  JSON-schema (`--output-schema`, in de strikte vorm die OpenAI eist).
- **Beide laten reviewen:** draai `gemini-review` en `chatgpt-review` en voeg samen met
  `gemini-review --samenvoegen Gemini=<map>/bevindingen.json ChatGPT=<map>/bevindingen.json`.
- **Model:** standaard het standaardmodel van codex; een ander met
  `CHATGPT_REVIEW_MODEL=<naam>`.
- Exitcode 3 betekent ook hier niet ingelogd of quotum op (het Plus-plan heeft een limiet
  per paar uur en per week).

## Claude-sessies terugvinden

`claude-sessies` (Python, alleen de standaardbibliotheek) maakt eerdere Claude Code-sessies doorzoekbaar, ook als ze
op claude.ai/code gearchiveerd zijn: de transcripten staan gewoon in `~/.claude/projects/` (op `/config`). Alleen
lezen; bekende geheimen (sleutels, tokens, wachtwoorden) worden in de index en alle uitvoer onleesbaar gemaakt.

| Opdracht | Wat |
| --- | --- |
| `claude-sessies lijst [-n 20] [--project woord]` | recente sessies |
| `claude-sessies zoek <woorden>` | zoeken in vragen, antwoorden en tool-aanroepen (`"zin"`, `woord*`) |
| `claude-sessies toon <id> [--tools]` / `export <id> [-o x.md]` | chat lezen of als Markdown bewaren |
| `claude-sessies overdracht <id>` | korte notitie om in een nieuwe sessie verder te gaan |
| `claude-sessies web [--poort 8765]` | webpagina met lijst, zoeken, lezen en export |

- **Webpagina:** `https://code.chotkan.nl/proxy/8765/`, achter de inlog van code-server (de server luistert alleen
  op 127.0.0.1). Dienst: `/custom-services.d/svc-claude-sessies` start `/config/bin/claude-sessies.sh`, dat het
  script uit deze repository draait en het na een crash opnieuw start (log: `/config/claude-sessies/web.log`).
- **Index:** SQLite met FTS5 in `/config/claude-sessies/index.db`; alleen gewijzigde transcripten worden opnieuw
  ingelezen (bij elke opdracht, en op de webpagina hooguit elke 30 s).
- **In Claude Code:** de skill `/sessies` (`~/.claude/skills/sessies/`) zoekt via dit commando en pakt een sessie
  weer op met de overdrachtsnotitie (`/sessies verder <id>`).
- **Bewaartermijn:** Claude Code ruimt transcripten op na `cleanupPeriodDays` in `~/.claude/settings.json` (staat op
  90). Wat langer moet blijven: exporteren als Markdown, buiten git.
