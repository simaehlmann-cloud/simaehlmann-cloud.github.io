# Repo simaehlmann-cloud.github.io

Dieses Repo ist die Homepage von Wisdompeak Apps
(`https://simaehlmann-cloud.github.io/`) und sorgt außerdem dafür, dass iOS
geteilte Drawmory- und MatheSnack-Links direkt in der App öffnet (Universal Links). Apple sucht die Freigabe immer im Wurzelverzeichnis
der Domain – bei GitHub Pages ist das dieses besondere Repo, nicht das Repo
`Drawmory`.

| Datei | Zweck |
|---|---|
| `.well-known/apple-app-site-association` | Freigabe für die App `de.drawmory.app` |
| `.nojekyll` | Ohne diese leere Datei liefert GitHub Pages Ordner mit Punkt (`.well-known`) nicht aus |
| `index.html`, `style.css`, `site.js` | Startseite mit allen Apps, YouTube, Über mich, Kontakt |
| `impressum.html`, `datenschutz.html` | Impressum und Datenschutzerklärung der Website |
| `404.html` | Eigene Fehlerseite für nicht vorhandene Adressen (Pfade absolut mit `/`) |
| `apps/<app>/` | Eine Seite pro App mit Screenshots und Beschreibung (erzeugt, siehe unten) |
| `robots.txt`, `sitemap.xml` | Für Suchmaschinen (Sitemap wird erzeugt) |
| `logo.svg`, `og-image.png`, `apple-touch-icon.png` | Logo, Vorschaubild für geteilte Links, Homescreen-Icon |

**Vor dem Hochladen:** In `apple-app-site-association` `DEINE_TEAM_ID` durch
die zehnstellige Team-ID ersetzen (dieselbe wie im Secret `IOS_TEAM_ID`).

Prüfen nach dem Hochladen: Im Browser
`https://simaehlmann-cloud.github.io/.well-known/apple-app-site-association`
öffnen – es muss der Text mit deiner Team-ID erscheinen, keine 404-Seite.

Die Seiten von FairMix und Drawmory (`/FairMix/`, `/Drawmory/`) bleiben davon
unberührt. Die Freigabe gilt nur für die Pfade `/Drawmory/open/…` und alte
Links `/Drawmory/#t=…` – Datenschutzerklärung und Impressum öffnen weiterhin
im Browser.

## Rechtstexte der Apps (`rechtliches/…`)

Die App-Repos (Zirkelwerk, MathFunctions Explorer, …) sind privat; GitHub Pages
läuft im kostenlosen Konto nur aus öffentlichen Repos. Deshalb liegen
Datenschutzerklärung und Impressum hier, je App ein Ordner.

| Ordner | Quelle | Datenschutz-URL in App Store Connect |
|---|---|---|
| `rechtliches/mathfunctions/` | Repo MathFunctions-Explorer, `npm run legal` → `docs/rechtliches/mathfunctions/` | `https://simaehlmann-cloud.github.io/rechtliches/mathfunctions/datenschutz.html` (normale App und Schulversion) |

Die Dateien hier nie von Hand ändern: im App-Repo ändern, `npm run legal`
ausführen und den Ordner `docs/rechtliches/mathfunctions/` hierher kopieren.

## App-Seiten aktualisieren (`apps/…`)

Die App-Seiten und die App-Liste auf der Startseite werden erzeugt, nicht von
Hand geschrieben:

1. Neue App oder geänderter Kurztext: `werkzeuge/apps.json` bearbeiten
   (Reihenfolge, Kategorie `lernen`/`schule`/`sport`/`freizeit`, Kurztext,
   optional `play` = Google-Play-Paket, `school` = App-Store-ID der
   Schul-Edition, `legal` = Ordner unter `rechtliches/`, oder `privacy` = Pfad
   der Datenschutzerklärung auf der Projektseite der App, z. B.
   `TacticBoard/datenschutz.html`; `iap: true` = gratis mit Vollversion per
   In-App-Kauf; `edu_discount: true` = Schulversion mit Bildungsrabatt ab 20
   Lizenzen; `hidden: true` = App-Seite wird erzeugt, die App erscheint aber
   nicht in der Liste und der Icon-Wand der Startseite, z. B. MathWarrior, das
   nur im Text „Über mich“ verlinkt ist).
2. Im Repo-Wurzelverzeichnis `python3 werkzeuge/app-seiten.py` ausführen.
   Das holt Beschreibung, Screenshots, Icon, Version und Preis aus dem App Store
   und schreibt `apps/<app>/` sowie die Liste in `index.html` (zwischen den
   Marken `APPS`, `WALL` und `SCHULEN`) sowie `sitemap.xml` neu.
   Zwischenüberschriften, die im App Store in GROSSBUCHSTABEN stehen, werden
   mit `werkzeuge/schreibweisen.txt` richtig geschrieben (Nomen groß). Meldet
   das Skript „Unbekannte Wörter“, diese dort in richtiger Schreibweise ergänzen.
3. Änderungen prüfen und committen.

Bei einer eigenen Domain `SITE` in `werkzeuge/app-seiten.py` sowie die
`og:`-Adressen und `canonical` in `index.html` anpassen.
