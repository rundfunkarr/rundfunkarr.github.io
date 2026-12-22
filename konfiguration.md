# Konfiguration

Die meisten Einstellungen nimmt man in der Weboberfläche unter **Einstellungen** vor. Einige
Werte lassen sich zusätzlich über Umgebungsvariablen setzen.

## Umgebungsvariablen

| Variable | Beschreibung |
| --- | --- |
| `PUID` | User-ID für Dateiberechtigungen<br>Standard: `1001` |
| `PGID` | Group-ID für Dateiberechtigungen<br>Standard: `1001` |
| `DOWNLOAD_FOLDER_PATH` | Pfad für fertige Downloads im Container<br>Standard: `/downloads` |
| `DOWNLOAD_TEMP_PATH` | Pfad für laufende Downloads (incomplete)<br>Standard: `$DOWNLOAD_FOLDER_PATH/incomplete` |
| `DOWNLOAD_FOLDER_PATH_MAPPING` | Download-Ordner aus Sicht von Sonarr/Radarr, falls abweichend ([Pfade](./einrichtung#pfade))<br>Standard: leer |
| `DATABASE_URL` | SQLite-Datenbankpfad<br>Standard: `file:./prisma/data/rundfunkarr.db` |
| `TVDB_API_KEY` | TVDB-v4-API-Key zum Initialisieren der Einstellungen (Legacy-Keys v2/v3 funktionieren nicht)<br>Standard: leer |
| `TVDB_PIN` | Optionaler TVDB-PIN für Subscriber-Keys<br>Standard: leer |
| `TMDB_API_KEY` | TMDB-API-Key zum Initialisieren der Einstellungen<br>Standard: leer |
| `MEDIATHEK_SOURCE` | Suchquelle zum Initialisieren der Einstellungen: `mediathekviewweb` oder `local`<br>Standard: `mediathekviewweb` |
| `NOTIFY_WEBHOOK_URL` | Webhook-Adresse für [Benachrichtigungen](./benachrichtigungen)<br>Standard: leer |
| `NOTIFY_WEBHOOK_HEADERS` | Zusätzliche [Webhook-Header](./benachrichtigungen#webhook-header), einer pro Zeile (`Name: Wert`)<br>Standard: leer |
| `NOTIFY_NTFY_URL`, `NOTIFY_NTFY_TOPIC`, `NOTIFY_NTFY_TOKEN` | ntfy-Server, Topic und optionales Token<br>Standard: leer (Server: `https://ntfy.sh`) |
| `NOTIFY_GOTIFY_URL`, `NOTIFY_GOTIFY_TOKEN` | Gotify-Server und App-Token<br>Standard: leer |
| `NOTIFY_DISCORD_WEBHOOK_URL` | Discord-Webhook-Adresse<br>Standard: leer |
| `POST_PROCESS_SCRIPTS_DIR` | Ordner für [Post-Processing-Skripte](./post-processing)<br>Standard: `scripts` neben der Datenbank (Docker: `/app/prisma/data/scripts`) |
| `DIAGNOSTICS_ADMIN_KEY` | Admin-Schlüssel für Diagnose, Verbindungstest und Protokoll einschließlich Export; mind. 32 Zeichen<br>Standard: leer (Zugriff gesperrt) |
| `AUTH_PUBLIC_URL` | Öffentlicher Ursprung hinter einem Reverse Proxy ([Sicherheit](./sicherheit#reverse-proxy))<br>Standard: leer |
| `AUTH_COOKIE_SECURE` | Sichere Sitzungscookies erzwingen<br>Standard: `false` |
| `LOG_LEVEL` | Mindeststufe für Server-Logs und das Protokoll: `debug`, `info`, `warn` oder `error`<br>Standard: `info` |
| `RULESET_REGEX_TIMEOUT_MS` | Maximale Laufzeit eines regulären Ausdrucks in [Rulesets](./rulesets) in ms (10–10000)<br>Standard: `100` |
| `RULESET_REGEX_COOLDOWN_MS` | Sperre eines Ausdrucks nach einer Zeitüberschreitung in ms (0–600000)<br>Standard: `60000` |
| `RULESET_REGEX_QUEUE_WAIT_MS` | Wartezeit einer Auswertung in der Warteschlange in ms (100–60000)<br>Standard: `2000` |
| `RULESET_REGEX_MAX_PENDING` | Maximal laufende und wartende Auswertungen (1–1024)<br>Standard: `64` |

Beim Serverstart werden nichtleere Werte aus `TVDB_API_KEY`, `TVDB_PIN`, `TMDB_API_KEY`,
`DOWNLOAD_FOLDER_PATH`, `MEDIATHEK_SOURCE` und den `NOTIFY_*`-Variablen in fehlende oder leere
Datenbank-Einstellungen übernommen. **Bereits gespeicherte Werte haben Vorrang.**

- Bei lokalen Installationen können die Variablen in `.env` stehen; Docker benötigt sie unter
  `environment` oder über `env_file`.
- Nach Änderungen ist ein Neustart nötig. Im Build werden keine Werte übernommen.
- Gespeicherte API-Zugangsdaten werden in der Settings-API maskiert; die Verbindungstests prüfen
  sie serverseitig.

### Single Sign-on {#oidc}

Diese Variablen richten [Single Sign-on mit OpenID Connect](./sicherheit#single-sign-on) ein. Sie
sind bisher nur im Docker-Image `main` verfügbar und kommen mit der nächsten Version nach 1.5.2.

| Variable | Beschreibung |
| --- | --- |
| `OIDC_ISSUER` | Aussteller-Adresse des OIDC-Anbieters; aktiviert Single Sign-on<br>Standard: leer (OIDC aus) |
| `OIDC_CLIENT_ID` | Client-ID der Anwendung beim Anbieter<br>Standard: leer |
| `OIDC_CLIENT_SECRET` | Client-Secret; leer lassen für öffentliche Clients (nur PKCE)<br>Standard: leer |
| `OIDC_TOKEN_AUTH_METHOD` | Anmeldung des Clients am Token-Endpunkt: `client_secret_basic` oder `client_secret_post` ([Authelia](./sicherheit#authelia))<br>Standard: leer (nach Angabe des Anbieters, bevorzugt `client_secret_post`) |
| `OIDC_REDIRECT_URL` | Weiterleitungsadresse mit dem Pfad `/api/auth/oidc/callback`; gleiche Adresse wie `AUTH_PUBLIC_URL`, falls beide gesetzt sind<br>Standard: `$AUTH_PUBLIC_URL/api/auth/oidc/callback` |
| `OIDC_SCOPES` | Angefragte Scopes (`openid` wird immer ergänzt)<br>Standard: `openid profile email groups` |
| `OIDC_ALLOWED_GROUPS` | Kommagetrennte Gruppen aus dem `groups`-Claim, die Zugriff erhalten<br>Standard: leer (alle Konten) |
| `OIDC_AUTO_REDIRECT` | Nicht angemeldete Seitenaufrufe direkt zum Anbieter weiterleiten<br>Standard: `true` |
| `OIDC_DISABLE_PASSWORD_LOGIN` | Passwort-Anmeldung abschalten, solange OIDC konfiguriert ist<br>Standard: `false` |

### Log-Level

`LOG_LEVEL` steuert, wie ausführlich der Server in die Container-Logs und in das Protokoll unter
**Diagnose & Protokoll** schreibt. Mit `info` erscheinen eingehende Suchanfragen, Ergebnisse,
Downloads, Skripte und Imports; `debug` ergänzt Details zu Suchschritten, Regelwerken,
Metadaten-Abfragen und Downloadschritten. Ungültige Werte werden mit einer Warnung ignoriert.

### Regelauswertung

Reguläre Ausdrücke aus Rulesets laufen in einem eigenen Worker mit Zeit- und Warteschlangenlimit.
Braucht ein Ausdruck länger als `RULESET_REGEX_TIMEOUT_MS`, meldet die Suche „Ein regulärer
Ausdruck benötigt zu viel Zeit“, und der Ausdruck bleibt für `RULESET_REGEX_COOLDOWN_MS`
gesperrt. „Die Regelauswertung ist ausgelastet“ erscheint, wenn zu viele Auswertungen anstehen
oder eine Auswertung länger als `RULESET_REGEX_QUEUE_WAIT_MS` warten muss. Auf langsamen Hosts
unter Last lassen sich die Grenzen mit den `RULESET_REGEX_*`-Variablen anheben. Werte außerhalb
des erlaubten Bereichs werden mit einer Warnung ignoriert.

## Ablage der Downloads

Unter Einstellungen → Allgemein → **Ablage** legst du fest, wo fertige Dateien im Download-Pfad
landen. Manuelle Downloads ohne Kategorie gehören zur Kategorie `default`.

| Ablage | Beispiel |
|--------|----------|
| Eigener Ordner pro Download (Standard) | `/downloads/tv/<ID>/Tatort.mkv` |
| Ordner pro Kategorie | `/downloads/tv/Tatort.mkv` |
| Direkt im Download-Pfad | `/downloads/Tatort.mkv` |

Der eigene Ordner pro Download entspricht SABnzbd. In den beiden gemeinsamen Ablagen überschreibt
RundfunkArr keine vorhandene Datei: Gibt es den Namen schon, bekommt der neue Download einen
Zusatz wie `Tatort (2).mkv`. „Löschen mit Dateien“ entfernt nur die Datei, die dieser Download
abgelegt hat, auch wenn inzwischen eine andere unter demselben Namen liegt. Sonarr und Radarr
importieren in allen drei Ablagen die einzelne Datei. Post-Processing-Skripte erhalten in den gemeinsamen Ablagen den gemeinsamen Ordner als
`$1`; ein Skript darf diesen Ordner dann nicht als Ganzes löschen.

## Metadaten-Quellen

RundfunkArr sucht Show-Informationen in dieser Reihenfolge:

1. **Lokale Datenbank** (`data/shows.json`): kein API-Key nötig
2. **TVDB**: wenn konfiguriert (v4-Key: Project-API-Key ohne PIN oder Subscriber-Key mit optionalem PIN; Legacy-Keys v2/v3 funktionieren nicht)
3. **TMDB**: wenn konfiguriert (kostenlos)

Für Shows, die nicht in TVDB/TMDB stehen, lassen sich Einträge in `data/shows.json` ergänzen,
siehe [Rulesets & Shows](./rulesets).

::: tip Sonarr und Serien mit Jahres-Staffeln
Manche Serien führt Sonarr mit Jahreszahlen als Staffeln, Late-Night-Shows zum Beispiel als
`S2026E20`. Damit RundfunkArr dieselbe Nummerierung liefert, braucht es einen TVDB-Key. TMDB
zählt die Staffeln bei solchen Serien einfach durch, aus `S2026E20` wird dann etwa `S13E09`. Mit
dieser Nummer kann Sonarr nichts anfangen und verwirft das Release („Unable to identify correct
episode(s)“). Wer den Key erst nachträglich einträgt, sollte danach unter Einstellungen → Cache
auf „Cache leeren“ klicken. Sonst bleibt die alte Nummerierung bis zum Ablauf des
Metadaten-Caches bestehen.
:::

## Weboberfläche

- **Dashboard**: Schnellsuche, Statuskacheln, aktive Downloads und letzte Aktivitäten
- **Suche**: direkte Suche in den Mediatheken mit Filtern, Mehrfachauswahl und Direktlinks
- **Downloads**: Warteschlange steuern und Historie verwalten
- **Suchabos**: Suchbegriffe regelmäßig prüfen und neue Sendungen melden oder laden
- **Serien** und **Filme**: zwischengespeicherte Serien aus TVDB und Filmsuche in den Mediatheken
- **Rulesets**: Zuordnungsregeln ansehen, prüfen und lokal überschreiben
- **Einstellungen**: Download-Pfad, Ablage, Qualität, Untertitel, MKV-Konvertierung, API-Keys
  (TVDB/TMDB/SRG SSR), Matching-Strategie und Schwellwerte,
  [Benachrichtigungen](./benachrichtigungen), Cache-TTL, Darstellung
- **Diagnose & Protokoll**: Systemdiagnose, Verbindungstest und Serverprotokoll
- **Setup-Wizard**: geführte Erstkonfiguration

Die Oberfläche folgt der Systemeinstellung für helle oder dunkle Darstellung und lässt sich unten
in der Seitenleiste oder unter Einstellungen → Darstellung umschalten.

### Vorschaubilder

Suche, Filme und Suchabos zeigen zu jedem Treffer ein Standbild. MediathekView liefert keine
Bilder, deshalb ruft RundfunkArr beim ersten Anzeigen die Sendungsseite des Senders einmal ab,
liest dort die Adresse des Vorschaubilds (`og:image`) aus und merkt sie sich in der Datenbank
(30 Tage, bei Fehlschlag einen Tag). Das Bild selbst lädt der Browser direkt vom Sender.

Abgerufen werden nur Seiten der öffentlich-rechtlichen Sender; SRF-Bilder kommen aus der
SRG-SSR-API, Serienposter aus TVDB. Unter Einstellungen → **Darstellung** lassen sich
Vorschaubilder und Serienposter getrennt abschalten; ohne Vorschaubilder ruft RundfunkArr keine
Sendungsseiten ab.
