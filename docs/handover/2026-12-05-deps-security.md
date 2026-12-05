# Übergabe 2026-12-05 — Abhängigkeiten und GitHub-Sicherheitsmeldungen

Modus DEPENDENCY-UPDATE, Stufe STANDARD. Zweig `fix/deps-security-2026-12`
(Basis `origin/main` = `7f71ef3`), **nicht gepusht**. Selbst abgenommen
(keine zweite Instanz) — Behebungsquote gilt als unbestätigt, bis CI und ein
späterer Lauf sie bestätigen.

## Prüfstand

- Systemzeit Sa 05.12.2026 17:29 CET. `git fetch`: `origin/main` stand auf
  `7f71ef3`, sechs Commits vor dem lokalen `main` (`745dfc7`). Gearbeitet
  wurde auf `origin/main`.
- Keine fremden Prozesse im Verzeichnis gefunden.

## Commits

| Commit | Inhalt | Wirkung auf den ausgelieferten Worker |
|---|---|---|
| `ffe4006` | `@cloudflare/vitest-pool-workers` (abgekündigt) → `@cloudflare/vitest-plugin` 1.10.3, vitest 4.1.12, wrangler 4.171.0, eslint 10.16.0, cross-spawn 7.1.2 u. a. | keine — Bundle byte-identisch zu `7f71ef3` (sha256 `d58aea9f…`) |
| `9229aae` | vitest + coverage-istanbul 5.1.2 (Inhalt von PR #22) | keine |
| `e996076` | `postal-mime` 2.7.5 → 4.2.1 (Inhalt von PR #14) | **ja** — Mail-Parser |
| (dieser) | Doku: VERIFICATION, CHANGELOG, AGENTS, architektur, diese Übergabe | keine |

Ursache der Warnungen (ein Punkt, viele Fundstellen): Das alte Testpaket
pinnte wrangler 4.124.0, eine miniflare-Alpha und zod 4.4.3 exakt; daran
hingen alle verwundbaren undici/sharp/ws/zod-Kopien. Der Nachfolger pinnt
kein wrangler. Overrides waren dadurch nicht nötig.

## Beweise (Befehl | wogegen | Ergebnis | Stand)

- `npm audit` | Arbeitsbaum | `found 0 vulnerabilities` | `e996076`; Ausgangsstand `7f71ef3`: `14 vulnerabilities (6 moderate, 7 high, 1 critical)`
- Lockfile-Abgleich der 15 offenen Dependabot-Warnungen gegen `first_patched_version` | `package-lock.json` | `behoben 15/15` | `e996076`; Negativprobe gegen `origin/main`: `behoben 0/15`
- `npm run lint -- --max-warnings=0` | Arbeitsbaum | Exit 0 | `e996076`
- `npm run test:coverage` | Arbeitsbaum | `Test Files 26 passed (26)`, `Tests 160 passed (160)`, 92,34/81,66/97,67/95,18 | `e996076`
- `npm run test:a11y` | Arbeitsbaum | `Tests 2 passed (2)` | `e996076`
- `npx wrangler deploy --dry-run` | echte `wrangler.jsonc`, kein Upload | `Total Upload: 302.79 KiB / gzip: 77.23 KiB`, `--dry-run: exiting now.` | `e996076`
- `npm ci` | Node 24.22.2 und 24.12.0 | Exit 0, einzige Meldung `npm warn deprecated node-domexception@1.0.0` | `e996076`
- `npm approve-scripts --allow-scripts-pending` | Arbeitsbaum | `No packages with unreviewed install scripts.` | `e996076`

Lockfile-Diff: alle Quellen `registry.npmjs.org`, alle mit `integrity`.
Neue transitive Pakete kommen aus wrangler 4.171 (`cloudflare`-SDK mit
node-fetch, form-data, agentkeepalive …), eslint (cacheable/keyv,
`@isaacs/nonrecursive-glob-match`) und vite (optional, nur Windows:
`napi-windows-process-start-time`). Installskripte weiterhin nur esbuild,
workerd, fsevents.

## postal-mime 2.7.5 → 4.2.1 (Changelog gelesen)

- Bruchstellen: 3.0.0 doppelte Kopfzeilen „erste gewinnt“; 4.0.0 Node ≥ 20,
  ESM-Pfad nach `dist/` (Import per Paketname unberührt), Typ von
  `Attachment.disposition`. `src/index.js` nutzt nur `PostalMime.parse()` und
  `subject/text/html`.
- Korpus 10 typische Mails / 30 Felder: 3 Abweichungen, alle angekündigt
  (doppelter Betreff → erster; kein Zeilenumbruch vor der Boundary).
- Verschachtelte Mail (Tiefe 250, ~0,5 MB), lokal Node: 2.7.5 358 ms, 4.2.1 48 ms.
- Kein veröffentlichtes GHSA für 2.7.5 gefunden (`gh api advisories?affects=postal-mime`:
  nur GHSA-f2hq-32vh-53cc für 3.0.0–4.0.7).

## Auffälligkeiten außerhalb des Auftrags

1. **Reihenfolgeabhängigkeit in Tests (vorbestehend):** `npx vitest run --sequence.shuffle --sequence.seed=1796488611347`
   scheitert auf `7f71ef3` und auf `e996076` gleich an
   `admin-google.test.js` › „the live counter reports …“. Ursache: der
   `beforeEach` leert `settings`, `trainers`, `addresses`, aber nicht
   `messages`; `grep -rn "DELETE FROM messages" test` → 0 Treffer
   (Positivkontrolle `DELETE FROM addresses` → 3). Nicht behoben.
2. ADR-0001 Punkt 1, `docs/oss-projekt-charta.md`, `docs/oss-umbau-konzept.md`
   nennen noch den alten Paketnamen; als historische Entscheidungs- und
   Konzepttexte unverändert gelassen.

## Offene Punkte

1. **Entscheidung: Warnung `node-domexception` hinnehmen?** Empfehlung: ja und
   als bekannte Fremdwarnung führen (Bedingung zum Entfernen: wrangler pinnt
   ein `cloudflare`-SDK ohne formdata-node 4). Alternative wäre wrangler ≤ 4.164
   plus Override für ws — das nächste Monats-Update brächte die Warnung zurück.
   Folge des Nichtstuns: die Vorgabe „Installation und CI-Log warnungsfrei“ ist
   unerfüllt und unkommentiert.
2. **Entscheidung: Reihenfolgeabhängigkeit beheben?** Empfehlung: ja, eigener
   kleiner Commit (`DELETE FROM messages` im `beforeEach`). Folge des
   Nichtstuns: der Test kann bei geänderter Ausführungsreihenfolge rot werden.
3. **Nicht prüfbar jetzt:** CI-Lauf dieses Stands und das Schließen der
   Dependabot-Warnungen — erst nach Push durch Christoph.
4. **Nicht prüfbar jetzt:** Live-Wirkung von postal-mime 4.2.1 — erst nach
   Deploy (dev zuerst, dann prod laut RUNBOOK) plus Probemail auf malzimail.at.

## Eingang für das nächste Audit

Vergleichsanker `7f71ef3` → dieser Zweig. Geändert: Testwerkzeug-Paket,
vitest-Hauptversion, wrangler, Mail-Parser-Hauptversion. Nicht neu zur
Diskussion: Code-Scanning bleibt bewusst aus (VERIFICATION, Externe
Kontrollen); jsdom bleibt auf 29.

## Nachtrag 05.12.2026 abends

- Der Zweig ist inzwischen auf `main` (`de0bab8`); CI-Run 47543812591 grün.
  Der Satz „nicht gepusht“ oben gilt damit nicht mehr.
- Offener Punkt 1 (Warnung `node-domexception`): behoben statt hingenommen,
  per `overrides.cloudflare.formdata-node = ^6.0.3`. Nachweise in
  VERIFICATION, Bedingung zum Entfernen in AGENTS.md.
- Offener Punkt 2 (Reihenfolgeabhängigkeit): behoben, `DELETE FROM messages`
  im `beforeEach` von `admin-google.test.js`. Vorher Seed 1796488611347 rot,
  danach fünf Seeds 160/160 grün.
- Offener Punkt 4 (Live-Wirkung postal-mime 4.2.1): weiterhin offen, braucht
  Deploy dev → prod und Probemail durch den Betreiber.
