# Repo simaehlmann-cloud.github.io

Die Homepage von Wisdompeak Apps ist nach **https://wisdompeak.de/** umgezogen
(Repo `simaehlmann-cloud/wisdompeak.de`). Dieses Repo leitet die alten Homepage-Adressen
dorthin weiter und sorgt außerdem dafür, dass iOS
geteilte Drawmory- und MatheSnack-Links direkt in der App öffnet (Universal Links). Apple sucht die Freigabe immer im Wurzelverzeichnis
der Domain – bei GitHub Pages ist das dieses besondere Repo, nicht das Repo
`Drawmory`.

| Datei | Zweck |
|---|---|
| `.well-known/apple-app-site-association` | Freigabe für die App `de.drawmory.app` |
| `.nojekyll` | Ohne diese leere Datei liefert GitHub Pages Ordner mit Punkt (`.well-known`) nicht aus |
| `index.html`, `impressum.html`, `datenschutz.html`, `apps/<app>/index.html` | Weiterleitungen auf dieselbe Seite unter wisdompeak.de |
| `404.html` | Eigene Fehlerseite für nicht vorhandene Adressen (Pfade absolut mit `/`) |
| `robots.txt` | Für Suchmaschinen (Sitemap liegt jetzt unter wisdompeak.de) |
| `logo.svg`, `style.css`, `site.js`, `og-image.png`, `apple-touch-icon.png` | Bleiben für die Fehlerseite und ältere geteilte Links |

**Vor dem Hochladen:** In `apple-app-site-association` `DEINE_TEAM_ID` durch
die zehnstellige Team-ID ersetzen (dieselbe wie im Secret `IOS_TEAM_ID`).

Prüfen nach dem Hochladen: Im Browser
`https://simaehlmann-cloud.github.io/.well-known/apple-app-site-association`
öffnen – es muss der Text mit deiner Team-ID erscheinen, keine 404-Seite.

Die Freigabe gilt nur für die Pfade `/Drawmory/open/…` und alte
Links `/Drawmory/#t=…` – Datenschutzerklärung und Impressum öffnen weiterhin
im Browser.

## Rechtstexte der Apps (`rechtliches/…`)

Die App-Repos (Zirkelwerk, MathFunctions Explorer, …) sind privat; GitHub Pages
läuft im kostenlosen Konto nur aus öffentlichen Repos. Deshalb liegen
Datenschutzerklärung und Impressum hier, je App ein Ordner.

| Ordner | Quelle | Datenschutz-URL in App Store Connect |
|---|---|---|
| `rechtliches/mathfunctions/` | Repo MathFunctions-Explorer, `npm run legal` → `docs/rechtliches/mathfunctions/` | `https://simaehlmann-cloud.github.io/rechtliches/mathfunctions/datenschutz.html` (normale App und Schulversion) |
| `rechtliches/todo-organizer/` | Repo ToDo-Organizer, `node make-legal-pages.js ../simaehlmann-cloud.github.io` | `https://simaehlmann-cloud.github.io/rechtliches/todo-organizer/datenschutz.html` (Englisch: `datenschutz-en.html`, Support: `./` und `index-en.html`) |
| `rechtliches/vorratskammer/` | Repo vorratskammer, in `app/`: `dart run tool/make_legal_pages.dart ../../simaehlmann-cloud.github.io` | `https://simaehlmann-cloud.github.io/rechtliches/vorratskammer/datenschutz.html` (Englisch: `datenschutz-en.html`, Support: `index.html` und `index-en.html`) |
| `rechtliches/mathe-jahrmarkt/` | Repo mathe-jahrmarkt, `npm run rechtliches` → Inhalt von `docs/` hierher kopieren | `https://simaehlmann-cloud.github.io/rechtliches/mathe-jahrmarkt/datenschutz.html` (Support: `./`); Schulversion `…/mathe-jahrmarkt/schule/datenschutz.html` (Support: `…/schule/`) |
| `rechtliches/mathesnack/` | Repo MatheSnack, `node make-legal-pages.js ../simaehlmann-cloud.github.io` | `https://simaehlmann-cloud.github.io/rechtliches/mathesnack/datenschutz.html` (Englisch: `datenschutz-en.html`, Support: `./`) |
| `rechtliches/sneakplay/` | Repo SneakPlay, `python3 tools/make-legal.py ../simaehlmann-cloud.github.io` | `https://simaehlmann-cloud.github.io/rechtliches/sneakplay/datenschutz.html` (Englisch: `datenschutz-en.html`, Support: `./`) |
| `rechtliches/kickmind/` | Repo KickMind, `python3 tools/make-legal.py ../simaehlmann-cloud.github.io` | `https://simaehlmann-cloud.github.io/rechtliches/kickmind/datenschutz.html` (Englisch: `datenschutz-en.html`, Support: `./`) |
| `rechtliches/partykeller/` | Repo partykeller, `python3 tools/make-legal.py ../simaehlmann-cloud.github.io` | `https://simaehlmann-cloud.github.io/rechtliches/partykeller/datenschutz.html` (Englisch: `datenschutz-en.html`, Support: `./`) |
| `rechtliches/fairseat/` | Repo FairSeat, `node make-legal-pages.js ../simaehlmann-cloud.github.io` | `https://simaehlmann-cloud.github.io/rechtliches/fairseat/datenschutz.html` (Englisch: `datenschutz-en.html`, Support: `./` und `index-en.html`) |
| `rechtliches/fairmix/` | Repo FairMix, `node make-legal-pages.js` → Ordner `docs/rechtliches/fairmix/` hierher kopieren | `https://simaehlmann-cloud.github.io/rechtliches/fairmix/datenschutz.html` (Englisch: `datenschutz-en.html`, Support: `./`) |
| `rechtliches/drawmory/` | Repo Drawmory, `node make-legal-pages.js ../simaehlmann-cloud.github.io` | `https://simaehlmann-cloud.github.io/rechtliches/drawmory/datenschutz.html` (Englisch: `datenschutz-en.html`, Support: `./`) |
| `rechtliches/turnierkompass/` | Repo turnierplaner, `node make-legal-pages.js ../simaehlmann-cloud.github.io` | `https://simaehlmann-cloud.github.io/rechtliches/turnierkompass/datenschutz.html` (Englisch: `datenschutz-en.html`, Support: `./` und `index-en.html`) |
| `rechtliches/zeigewerk/` | Repo tafelregie, `node tools/rechtsseiten.js ../simaehlmann-cloud.github.io` | `https://simaehlmann-cloud.github.io/rechtliches/zeigewerk/datenschutz.html` (Englisch: `datenschutz-en.html`, Support: `./` und `index-en.html`) |
| `rechtliches/ascheplatz/` | Repo Ascheplatz, alle Dateien aus `docs/` unverändert hierher kopieren | `https://simaehlmann-cloud.github.io/rechtliches/ascheplatz/datenschutz.html` (Englisch: `privacy-en.html`, Support: `./` und `support-en.html`) |

Die Dateien hier nie von Hand ändern: im App-Repo ändern, `npm run legal`
ausführen und den Ordner `docs/rechtliches/mathfunctions/` hierher kopieren.

`ToDo-Organizer/` enthält Weiterleitungen von den alten Adressen der Seiten. Sie greifen erst,
wenn das Repo ToDo-Organizer privat ist und dort keine GitHub Pages mehr laufen.
Ebenso `vorratskammer/` für die alten Adressen der Vorratskammer (Repo vorratskammer).
Ebenso `mathe-jahrmarkt/` für die alten Adressen des Mathe-Jahrmarkts und der Schulversion (Repo mathe-jahrmarkt).
Ebenso `SneakPlay/` für die alten Adressen von SneakPlay (Repo SneakPlay).
Ebenso `KickMind/` für die Adressen, die anfangs für KickMind vorgesehen waren (Repo KickMind, dort GitHub Pages nicht einschalten).
Ebenso `Ascheplatz/` für die Adressen, die anfangs für Ascheplatz vorgesehen waren (Repo Ascheplatz, dort GitHub Pages nicht einschalten).
Ebenso `FairSeat/` für die alten Adressen von FairSeat (Repo FairSeat). Diesen Ordner nie löschen: FairSeat bis 2.1.1
verlinkt beim Weiterempfehlen fest auf `/FairSeat/fairseat/download.html`.
Ebenso `FairMix/` für die alten Adressen von FairMix (Repo FairMix).
Ebenso `turnierplaner/` für die alten Adressen von Turnierkompass, früher TurnierPro (Repo turnierplaner). Diesen Ordner nie löschen:
Die App bis 1.2.1 verlinkt beim Weiterempfehlen fest auf `/turnierplaner/download.html`.

`MatheSnack/` enthält Weiterleitungen von den alten Adressen **und** die Hinweisseite `MatheSnack/open/`,
auf die alle QR-Codes der App zeigen. Diesen Ordner nie löschen oder umbenennen: Die Adresse steht fest in
der App und in der Freigabedatei. Er greift erst, wenn das Repo MatheSnack keine GitHub Pages mehr hat.

`Drawmory/` enthält ebenso Weiterleitungen **und** die Hinweisseite `Drawmory/open/`, auf die alle QR-Codes und geteilten
Links der App zeigen. Diesen Ordner nie löschen oder umbenennen: Die Adresse steht fest in der App und in der
Freigabedatei. Er greift erst, wenn das Repo Drawmory privat ist und dort keine GitHub Pages mehr laufen.

## Wichtig: keine Custom Domain in diesem Repo

Hier darf **keine** eigene Domain eingetragen werden (Settings → Pages → Custom domain, Datei
`CNAME`). GitHub würde sonst alle Adressen unter simaehlmann-cloud.github.io umleiten, auch
`.well-known/`, `rechtliches/` und die Projektseiten. Apple folgt bei Universal Links keinen
Weiterleitungen, Drawmory- und MatheSnack-Links würden dann nicht mehr in der App öffnen.

App-Seiten und Startseite werden jetzt im Repo `wisdompeak.de` gepflegt (`werkzeuge/app-seiten.py`).
