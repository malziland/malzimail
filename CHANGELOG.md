# Changelog

Alle nennenswerten Änderungen an diesem Projekt werden hier dokumentiert.
Format angelehnt an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/); Versionierung nach [SemVer](https://semver.org/lang/de/).

## [Unveröffentlicht]

### Sicherheit
- **Mail-Parser `postal-mime` 2.7.5 → 4.2.1** (einzige Änderung am ausgelieferten Worker): Sicherheits-Release für das Einlesen fremder Mails. Tief verschachtelte Nachrichten kosten nicht mehr Rechenzeit im Verhältnis Verschachtelungstiefe × Mailgröße, Absender-Domains werden nach RFC 5322 gelesen. Sichtbare Unterschiede: Hat eine Mail zwei Betreffzeilen, gilt jetzt die erste statt der letzten; am Ende eines Textteils fehlt ein überzähliger Zeilenumbruch.
- **Alle 15 offenen Dependabot-Warnungen behoben** (undici, sharp, `@vitest/mocker`) sowie weitere `npm audit`-Funde (ws, zod, cross-spawn, minimatch). Betraf nur Entwicklungs- und Testwerkzeuge, nie den ausgelieferten Worker.

### Geändert (Wartung)
- Testwerkzeug `@cloudflare/vitest-pool-workers` (abgekündigt) ersetzt durch den Nachfolger `@cloudflare/vitest-plugin` 1.10.3; `vitest` + `@vitest/coverage-istanbul` 4.1.11 → 5.1.2; `wrangler` 4.124.0 → 4.171.0; `eslint` 10.9.1 → 10.16.0; `globals` 17.15.0; `axe-core` 4.14.1.
- Installation wieder warnungsfrei: `formdata-node` unter dem `cloudflare`-SDK von wrangler per `overrides` auf 6.x gehoben, damit entfällt die Meldung über das veraltete `node-domexception`. Kein Einfluss auf den ausgelieferten Worker (Bundle byte-gleich).

### Behoben
- Ein Test (`admin-google.test.js`) hing von der Ausführungsreihenfolge ab: Mails eines früheren Tests blieben liegen. Der Test räumt jetzt auch die Tabelle `messages` vorher leer.

## [1.1.3] – 2026-07-29

Reines Wartungs-Release: **am ausgelieferten Code wurde kein einziges Byte geändert** (`git diff v1.1.2..v1.1.3 -- src/ public/ migrations/` ist leer). Live auf malzimail.at seit 29.07.2026, Version `3ac1e230`.

### Geändert (Wartung — keine Auswirkung auf den laufenden Dienst)
- **Abhängigkeiten aktualisiert** (löst sieben offene Dependabot-PRs auf einmal auf): `wrangler` 4.100.0 → 4.115.0, `@cloudflare/vitest-pool-workers` 0.16.15 → 0.19.0, `vitest` + `@vitest/coverage-istanbul` 4.1.8 → 4.1.10, `eslint` 10.5.0 → 10.8.0, `globals` 17.6.0 → 17.8.0, `postal-mime` 2.7.4 → 2.7.5. GitHub-Actions `checkout` und `setup-node` auf v7 gehoben (weiterhin auf Commit-SHA gepinnt).
- **Installations-Skripte sind jetzt ausdrücklich freigegeben** (`allowScripts` in `package.json`): npm führt Skripte von Abhängigkeiten künftig nur noch nach Freigabe aus — ein Schutz gegen Supply-Chain-Angriffe. Freigegeben sind genau `esbuild`, `workerd` und `fsevents`; alle drei laden nur ihre eigene Programmdatei nach und werden nicht ausgeliefert. Ohne diesen Eintrag hätte die nächste große npm-Version die Test- und Deploy-Werkzeuge lahmgelegt.
- **`jsdom` bleibt bewusst auf Version 29** (Eintrag in `dependabot.yml`): Version 30 verlangt eine neuere Node-Version als die hier installierte und würde bei jedem `npm install` eine Warnung erzeugen — ohne Gegenwert, da `jsdom` nur die Barrierefreiheits-Tests trägt.
- **Bekannte Schwachstelle in einem Test-Werkzeug geschlossen** (`brace-expansion`, DoS-Risiko, transitiv über `eslint` → `minimatch`). Betraf nur die Entwicklungsumgebung, nie den ausgelieferten Worker; `npm audit` meldet jetzt null Funde — auch inklusive Entwicklungs-Werkzeugen.

### Hinzugefügt
- **15 zusätzliche Tests** (145 → 160) für Randfälle, die bisher ungeprüft waren: Rechtskontext mit nur teilweise ausgefüllten Betreiberdaten (jedes optionale Feld muss zu `''` werden, statt `undefined` ins Impressum zu schreiben), fehlende `MAIL_DOMAIN`, Cookie-Sonderfälle und — sicherheitsrelevant — dass `withSecurity` eine bereits gesetzte CSP **nicht** überschreibt (das ist der Mechanismus, der E-Mails im iframe korrekt darstellt). Branch-Abdeckung 80,07 % → 81,66 %; damit liegt wieder Luft über der 80-%-Schwelle, an der zuvor ein Update-PR gescheitert war.
- **Dependabot-Updates laufen unbeaufsichtigt durch.** Statt eines PRs je Paket im Wochentakt gibt es monatliche Sammel-PRs (getrennt nach Produktions-Abhängigkeiten, Entwicklungs-Werkzeugen und GitHub-Actions), die sich bei grüner CI selbst mergen (neuer Job `dependabot-auto-merge` in `ci.yml`). Sicherheitsnetz ist `needs: [check, secret-scan]`: ohne beide grünen Jobs startet der Merge gar nicht. **Ausnahme:** ein Hauptversionssprung einer ausgelieferten Abhängigkeit wird nicht automatisch gemergt, sondern bleibt mit einem erklärenden Kommentar offen liegen. Ein Merge bewegt ausschließlich `main` — der Deploy nach malzimail.at bleibt wie bisher Handarbeit.

## [1.1.2] – 2026-07-14

### Behoben (interne Sicherheitsprüfung — Laufzeit)
- **„Workshop stoppen“ ist jetzt verlässlich:** Postfächer werden immer zuerst lokal gelöscht und der Link deaktiviert — auch wenn Google im Moment des Stopps nicht erreichbar ist. Betroffene Google-Konten werden dann automatisch beim nächsten Aufräum-Lauf entfernt, und der Admin bekommt eine Meldung statt eines stillen Fehlschlags.
- **Login-IP-Adressen werden nicht mehr dauerhaft gespeichert:** Die Einträge der Anmelde-Drosselung werden bei erfolgreichem Login sofort und sonst automatisch nach kurzer Zeit (Aufräum-Lauf) gelöscht — im Einklang mit der Datenschutzseite.
- **Keine verwaisten Google-Konten mehr:** Schlägt das Aufräumen nach einem halb angelegten Konto fehl, wird das Konto vorgemerkt und beim nächsten Lauf sicher gelöscht.
- **Aufbewahrung folgt der eingestellten Laufzeit:** Wird die Lebensdauer über 48 h gestellt, verschwinden Mails aktiver Postfächer nicht mehr vorzeitig.
- **Doppelklick auf „Workshop starten“** erzeugt keinen zweiten Link mehr (Knopf wird beim Absenden gesperrt).
- **Aufräum-Lauf effizienter:** Google-Konten werden mit einem gemeinsamen Zugangstoken gelöscht (statt eines pro Konto).

### Entfernt
- **`ADMIN_KEY` (versteckter Zweit-Login per `/admin?key=…`) ersatzlos entfernt.** Einziger Admin-Login ist das Passwort. Falls die Variable je gesetzt war: der normale Passwort-Login ist davon unberührt.

## [1.1.1] – 2026-07-14

### Hinzugefügt
- **Enterprise-Doku-Fundament** (Angleichung an die Prompt-Familie PROJEKTSTART/CHANGE DELIVERY/KURZAUDIT/LANGAUDIT): `AGENTS.md` (Arbeitsregeln für KI-Assistenten), `docs/RUNBOOK.md` (Deploy/Rollback/Notfall — Rollback auf `v1.0.1` real geprobt), `docs/SECURITY-MODEL.md` (Sicherheits- und Datenskizze), `docs/FLAGS.md` (Schalter-Register), `docs/VERIFICATION.md` (Nachweis-Matrix), `docs/adr/ADR-0001` (Grundsatzentscheidungen rückwirkend dokumentiert).
- **End-to-End-Test des Teilnehmerflusses** (Link → Adresse → Mail-Eingang → Lesen → Export, ausschließlich über echte Worker-Einstiege).
- **Automatischer Barrierefreiheits-Check** (`npm run test:a11y`, axe-core auf Teilnehmer-App + Startseite) als eigener CI-Schritt; manueller Tastatur-Smoketest in `docs/funktionstest.md` dokumentiert.
- `.gitattributes` (einheitliche LF-Zeilenenden) und optionaler Pre-Commit-Hook (`.githooks/`, aktivierbar per `git config core.hooksPath .githooks`).

### Behoben
- Coverage-Messung stolpert nicht mehr über Nicht-Code-Dateien in `src/` (z. B. macOS `.DS_Store`): Instrumentierung auf `src/**/*.js` begrenzt.
- **CI-Secret-Scan lief auf jedem Pull-Request rot** (gitleaks-action v3 verlangt seit einem Breaking Change ein `GITHUB_TOKEN`) — dadurch blieben alle Dependabot-Update-PRs hängen. Token ergänzt, minimale `permissions: contents: read` gesetzt, GitHub-Actions zusätzlich auf unveränderliche Commit-SHAs gepinnt.

### Doku (interne Sicherheitsprüfung 2026-07-14)
- Doku-Korrekturen: SECURITY-MODEL nannte PBKDF2 600k statt real 100k und Cookie `SameSite=Strict` statt real `Lax`; das alte Selbst-Audit hat jetzt einen Überholt-Hinweis; Coverage-Schwellen einheitlich (90/90/90/80); Secret-/Flag-Register ergänzt.
- Eine interne Sicherheitsprüfung wurde durchgeführt; offene Punkte werden vertraulich nachverfolgt und über dev-getestete Änderungen behoben (dieser Patch berührt keinen Worker-Code). Schwachstellen bitte vertraulich melden, siehe [SECURITY.md](SECURITY.md).

## [1.1.0] – 2026-07-13

### Geändert
- **Komplett neues Erscheinungsbild (malziland-Corporate-Design):** alle Seiten (Startseite, Teilnehmerseite, Admin, Setup-Assistent, Rechtsseiten) auf die malziland-Farbwelt umgestellt — Hell (Warmweiß-„Papier“-Look) als Standard, Dunkel-Theme nach CI-Leitfaden Kap. 11. Struktur, Texte und Abläufe sind unverändert (reiner Design-Wechsel).
- **Hell/Dunkel-Umschalter** (Mond/Sonne) auf jeder Seite; die Wahl wird im Browser gemerkt (`localStorage`-Schlüssel `ml_theme`). Kein Farbblitz beim Laden: ein winziges Theme-Snippet im Seitenkopf ist per SHA-256-Hash in der CSP freigegeben — weiterhin **kein `unsafe-inline`**; ein Wächter-Test hält Snippet und Hash synchron.
- **Statusfarben:** Positives („Workshop läuft“, „ok“, „verbunden“) in Teal; Gelb = gestoppt, Rot = Fehler (im Dunkel-Theme in den gewohnten kräftigen Tönen). „Workshop stoppen“ + Bestätigungs-Modal tragen als Signal jetzt Rost.
- **Schrift:** selbst gehostetes Poppins (SIL Open Font License, Lizenztext liegt im Font-Ordner) statt Systemschrift-Mix.
- **Footer einzeilig** und auf jeder Instanz mit festem Urheber-Credit „powered by malziland“ (die frühere instanzabhängige Umschreibung in `finalize()` ist entfernt; Tests entsprechend angepasst).
- Dekorative Glyphen (★ ▶ ⏹ ⏸ ⚠️ ⬆) durch schlichte Stroke-Icons ersetzt; Texte unverändert.

### Hinzugefügt
- **Markenflächen:** Favicon + App-Icons (malziland-m-Medaillon), `theme-color`, m-Wasserzeichen auf ruhigen Flächen.
- `TRADEMARKS.md` (zweisprachige Marken-Ausnahme zur MIT-Lizenz) + eigene Lizenz-Datei im Marken-Ordner `public/img/brand/`.
- Neue Stylesheet-Architektur: zentrale Design-Token in `public/tokens.css` (Hell + Dunkel), eingebunden von `landing.css`/`app.css`/`shell.css`; Doku in `docs/design-ci.md`.

### Unverändert (bewusste Ausnahmen)
- QR-Code bleibt schwarz auf weiß (Lesbarkeit), Mail-Inhalte werden weiterhin auf weißem Grund gezeigt (Mails sind für Weiß gestaltet), die Mail-iframe-Sonder-CSP bleibt unangetastet.

## [1.0.1] – 2026-06-14

### Behoben
- **Eingeloggt bleiben auf dem Smartphone:** Das Admin-Session-Cookie ist jetzt `SameSite=Lax` (vorher `Strict`). Beim Schließen und erneuten Öffnen des Browsers (vor allem iOS Safari) bleibt man nun angemeldet. Der CSRF-Schutz bleibt erhalten — Cross-Site-POSTs werden weiterhin blockiert (Cookie wird dort nicht mitgesendet) und die Origin-Prüfung greift zusätzlich.
- **Mobile-Ansicht:** Der Kopier-Button rutscht nicht mehr unter das Adress-/Passwort-Feld, sondern bleibt daneben.

### Geändert
- Repo aufgeräumt (toter Code und ungenutztes CSS entfernt); Dokumentation auf den veröffentlichten Stand aktualisiert.

## [1.0.0] – 2026-06-14

Erste öffentliche Version von malziMAIL — ein selbst-hostbarer Wegwerf-Identitäts-Dienst für Workshops und Schulungen, komplett auf Cloudflare (Workers + D1 + Email Routing + Cloud Identity Free). Jede teilnehmende Person erhält eine temporäre E-Mail-Adresse, die zugleich ein Wegwerf-Google-Login (Gemini, NotebookLM, „Mit Google anmelden“) ist; Postfach und Login verschwinden nach dem Workshop automatisch wieder.
