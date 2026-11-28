# CLAUDE.md

Dieses Repo ist die **statische Marketing-Landing-Page für chatbieger.com**,
gehostet über **GitHub Pages**. Es ist **öffentlich** und bewusst unabhängig
vom Produkt-Monorepo (`~/chatbieger-app`) — kein gemeinsamer Build, keine
npm-Workspace-Verknüpfung.

## Stand: nur das WordPress-Plugin (seit 28.11.2026)

`index.html` zeigt ausschließlich das WordPress-Plugin ChatBieger und nur, was
es tatsächlich kann. Quelle der Wahrheit dafür ist `~/chatbieger-wp`
(`chatbieger/readme.txt`, deutsche Begriffe aus `dev/i18n/de.py`, Screenshots
aus `directory-assets/`). Neue Plugin-Funktionen erst hier nennen, wenn sie
veröffentlicht sind.

Ältere Stände liegen in Branches: **`v1.0`** (erste Website) und **`v2.0`**
(Landing für die v2-Vision mit Kommunen-, Handwerk-, Hausverwaltungs- und
Unterlagen-Seiten). Die Abschnitte unten beziehen sich auf diese ältere
Produktlinie.

## Quelle der Wahrheit für Inhalte und Design

Mission, Messaging und Design-Assets leben **nicht hier**, sondern im
Produkt-Repo. Vor jeder inhaltlichen oder gestalterischen Änderung dort
nachlesen (Session am besten mit `claude --add-dir ~/chatbieger-app` starten,
oder die Dateien per absolutem Pfad lesen):

- `~/chatbieger-app/docs/vision.md` — die Vision für v2. Solange die noch
  nicht ausgefüllt ist, gibt es keine belastbare Grundlage für Website-Inhalte.
- `~/chatbieger-app/docs/learnings-v1.md` — was v1 gelehrt hat (Hintergrund,
  keine Vorlage für Website-Texte)
- `~/chatbieger-app/marke/` — Logo-Quelldatei und Favicon
- Die alte PR-FAQ, aus der die v1-Website abgeleitet war, liegt im
  Produkt-Repo im Branch `v1.0` unter `docs/PR-FAQ.md`.

Assets, die die Website braucht, werden von dort **hierher kopiert**
(GitHub Pages muss alles selbst ausliefern) — aber die Quelle bleibt drüben.
Bei Abweichungen gewinnt das Produkt-Repo; hier nachziehen, nie umgekehrt.

## Dieses Repo ist öffentlich — was hier NICHT hingehört

- Interne FAQs, Roadmap- und Strategie-Überlegungen aus der PR-FAQ
  (die Website ist eine redaktionelle *Ableitung*, keine Kopie)
- Alles aus `tenants/` (Kundendaten des Produkt-Repos), Secrets, `.env`-Werte
- Interna über Deployment, Architektur oder ausgeschlossenen Scope des Produkts

Im Zweifel: Inhalte so schreiben, wie sie ein Interessent auf einer
öffentlichen Produktseite erwarten würde.

## Drift-Check

Entfällt im Baustellen-Modus. Sobald `~/chatbieger-app/docs/vision.md`
steht, wird die Website aus der neuen Vision heraus neu gebaut — nicht aus
dem v1-Stand fortgeschrieben.

## Rahmenbedingungen

- **Sprache:** Deutsch (wie das Produkt — Prototyp ist bewusst German-only)
- **Statisch:** kein Framework-Zwang; was immer gebaut wird, muss als
  statische Dateien auf GitHub Pages laufen (kein Server, keine API-Keys
  im Client)
- **Produktname:** ChatBieger. Die Domain ist chatbieger.com.
  Das Beispiel-Unternehmen "MBB" aus dem Produkt-Repo ist ein Demo-Tenant,
  nicht der Produktname.

## Git-Ablauf

- **Keine Pull Requests.** Fertige Änderungen werden direkt auf `main`
  gepusht; GitHub Pages veröffentlicht von dort.
- Es gibt keinen `dev`-Branch. Ein Arbeitsbranch der Sitzung darf mitlaufen,
  maßgeblich ist `main`.
- Vor dem Push prüfen, dass die Seite unverändert bzw. wie beabsichtigt
  aussieht — `main` ist sofort live.
