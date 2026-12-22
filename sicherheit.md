# Anmeldung & Sicherheit

## Diagnose und Protokoll schützen

Diagnose, Verbindungstest und Protokoll sind durch einen eigenen Admin-Schlüssel geschützt. Ohne
gültige Konfiguration bleiben `/api/logs` und `/api/diagnostics` gesperrt.

1. Einen zufälligen Schlüssel erzeugen:

   ```bash
   openssl rand -hex 32
   ```

2. Als `DIAGNOSTICS_ADMIN_KEY` in der Serverumgebung setzen und den Server neu starten. Die
   mitgelieferte Compose-Datei übernimmt den Wert aus `.env`.
3. Auf **Diagnose & Protokoll** den Schlüssel eingeben.

Die Seite behält den Schlüssel nur im Arbeitsspeicher, bis sie gesperrt, verlassen oder neu
geladen wird. Auch der Textexport verlangt ihn. Direkte API-Aufrufe verwenden den Header
`X-RundfunkArr-Admin-Key`; der Schlüssel gehört nicht in die URL. Außerhalb eines
vertrauenswürdigen Netzes HTTPS verwenden.

Freigeschaltete Administratoren können interne Sonarr-/Radarr-Adressen testen, auch
Docker-Hostnamen und Loopback-Adressen. Weiterleitungen werden abgelehnt; der Admin-Schlüssel wird
nicht an die Zielanwendung gesendet. Dieser Schutz gilt nur für Diagnose und Protokoll, nicht für
die übrige Anwendung.

Bei aktivierter Anmeldung ist zusätzlich eine gültige Browser-Sitzung erforderlich. Direkte
schreibende API-Aufrufe benötigen außerdem einen passenden `Origin`-Header. Der
Integrationsschlüssel für Sonarr/Radarr ersetzt weder die Sitzung noch den Diagnose-Schlüssel.

## Optionale Anmeldung

Unter **Einstellungen → Allgemein → Sicherheit** lässt sich ein Anmeldeformular mit Benutzername
und Passwort aktivieren. Standardmäßig ist die Anmeldung aus, damit bestehende Installationen
unverändert starten. Neue Passwörter benötigen mindestens 12 Zeichen und werden ausschließlich als
gesalzener scrypt-Hash gespeichert.

Bei aktivierter Anmeldung gelten folgende Zugriffswege:

- **Browser:** Loginformular; die Sitzung läuft nach 12 Stunden ab, mit „30 Tage angemeldet
  bleiben“ nach 30 Tagen. Abmelden widerruft die Sitzung auf dem Server.
- **Sonarr/Radarr/Prowlarr:** den **Integrationsschlüssel** aus den Sicherheitseinstellungen als
  API-Key sowohl im Newznab-Indexer als auch im SABnzbd-Download-Client eintragen. Vorher
  beliebige Werte funktionieren dann nicht mehr. `apikey` als URL-Parameter und `X-Api-Key` als
  Header werden unterstützt.
- Der Integrationsschlüssel gilt nur für die SABnzbd-/Newznab-Schnittstellen, nicht für die
  Verwaltungs-API. NZB-Links aus authentifizierten Suchantworten erhalten eine Signatur für genau
  diese Datei, damit der Download ohne Browsercookie gelingt.
- Interne Adressen und Docker-Netze bleiben nutzbar. Es gibt keine automatische
  Anmeldeausnahme für lokale Adressen oder `X-Forwarded-For`.
- `/api/health` bleibt für Container-Healthchecks ohne Anmeldung erreichbar und liefert
  ausschließlich einen allgemeinen Status.

::: warning Integrationsschlüssel nach dem Aktivieren neu eintragen
Bei jedem Wechsel von deaktivierter zu aktivierter Anmeldung wird der Integrationsschlüssel
automatisch ersetzt, auch beim erneuten Aktivieren eines vorhandenen Kontos. Den neuen Wert
**nach dem Speichern** in den verbundenen Anwendungen eintragen; alte Schlüssel und NZB-Links
werden ungültig.
:::

Änderungen bei bereits aktivierter Anmeldung erfordern das aktuelle Passwort und melden andere
Sitzungen ab. Dabei bleibt der Integrationsschlüssel erhalten, sofern nicht ausdrücklich ein neuer
erzeugt wird. Das Abschalten öffnet Oberfläche und APIs wieder, daher vorher die Erreichbarkeit auf
ein vertrauenswürdiges Netz begrenzen.

Docker legt die Authentifizierungstabellen beim Start auch für vorhandene Datenbanken an. Bei
nativer Installation vor dem Start `npx prisma migrate deploy` oder den bereits verwendeten
`npx prisma db push`-Ablauf ausführen.

### Passwort vergessen

Auf dem Server mit Zugriff auf dieselbe Datenbank ausführen:

```bash
node scripts/reset-auth.mjs --confirm

# im Container
docker exec rundfunkarr node /app/scripts/reset-auth.mjs --confirm
```

Das deaktiviert die Anmeldung, löscht das Passwort, widerruft alle Sitzungen und ersetzt den
Integrationsschlüssel. Danach im vertrauenswürdigen Netz ein neues Konto konfigurieren. Ein
Neustart allein löscht keine Anmeldung. Ist [Single Sign-on](#single-sign-on) eingerichtet, bleibt
die Anmeldung auch danach Pflicht.

## Single Sign-on mit OpenID Connect {#single-sign-on}

::: info Noch nicht in Version 1.5.2 enthalten
Single Sign-on ist bisher nur im Docker-Image `main` verfügbar und kommt mit der nächsten Version
nach 1.5.2.
:::

Statt oder zusätzlich zum Anmeldeformular kann sich RundfunkArr an einen OpenID-Connect-Anbieter
wie [Pocket ID](https://pocket-id.org), Authentik, Authelia oder Keycloak anbinden. Die
Konfiguration erfolgt ausschließlich über
[Umgebungsvariablen](./konfiguration#oidc). Das Client-Secret wird
weder in der Datenbank gespeichert noch protokolliert. Die Endpunkte des Anbieters ermittelt
RundfunkArr über `$OIDC_ISSUER/.well-known/openid-configuration`.

1. Beim Anbieter einen Client anlegen. Als Weiterleitungsadresse
   `https://rundfunk.example.com/api/auth/oidc/callback` eintragen, als Adresse nach dem Abmelden
   (Post-Logout-Redirect) `https://rundfunk.example.com/login`.
2. In der Serverumgebung setzen, z. B. in `.env`:

   ```bash
   AUTH_PUBLIC_URL=https://rundfunk.example.com
   OIDC_ISSUER=https://id.example.com
   OIDC_CLIENT_ID=…
   OIDC_CLIENT_SECRET=…
   # optional: nur Mitglieder dieser Gruppen
   OIDC_ALLOWED_GROUPS=rundfunkarr
   ```

3. Bei nativer Installation `npx prisma migrate deploy` ausführen, dann den Server neu starten.

::: warning Zugriff auf Gruppen beschränken
Ohne `OIDC_ALLOWED_GROUPS` erhält jedes Konto, das sich beim Anbieter für diesen Client anmelden
darf, vollen Zugriff auf Oberfläche und Einstellungen. Bei einem Anbieter mit mehreren Konten
deshalb die Gruppen setzen oder den Zugriff auf den Client beim Anbieter einschränken.
:::

::: warning Integrationsschlüssel nach dem Einrichten neu eintragen
War die Anmeldung vorher deaktiviert, war der Integrationsschlüssel ohne Anmeldung lesbar. Er wird
deshalb beim ersten Start mit OIDC ersetzt. Den neuen Wert unter **Einstellungen → Allgemein →
Sicherheit** abrufen und in Sonarr, Radarr und Prowlarr eintragen.
:::

### Authelia

Manche Anbieter akzeptieren am Token-Endpunkt nur die Methode, die beim Client eingetragen ist.
Authelia verwendet dafür standardmäßig `client_secret_basic`. Dann entweder
`OIDC_TOKEN_AUTH_METHOD=client_secret_basic` setzen oder in Authelia beim Client
`token_endpoint_auth_method: client_secret_post` eintragen.

### Anmelden und Abmelden

- Ohne gültige Sitzung leitet jede Seite direkt zum Anbieter weiter. Nach der Anmeldung geht es zur
  ursprünglich aufgerufenen Seite zurück. Mit `OIDC_AUTO_REDIRECT=false` erscheint stattdessen die
  Anmeldeseite mit einer Schaltfläche für Single Sign-on.
- Die Anmeldung läuft immer über die Adresse aus `OIDC_REDIRECT_URL` bzw. `AUTH_PUBLIC_URL`. Wer
  RundfunkArr über eine andere Adresse öffnet, etwa die IP-Adresse im lokalen Netz, wird zuerst
  dorthin weitergeleitet und bleibt nach der Anmeldung dort.
- Die Sitzung läuft nach 12 Stunden ab.
- Mit `OIDC_ALLOWED_GROUPS` erhalten nur Konten Zugriff, deren `groups`-Claim eine der Gruppen
  enthält (exakter Vergleich). Fehlt der Claim im ID-Token, wird der Userinfo-Endpunkt gefragt.
  Andere Konten sehen eine Seite „Kein Zugriff“. Gruppen werden bei der Anmeldung geprüft,
  Änderungen wirken ab der nächsten Anmeldung.
- Abmelden beendet die lokale Sitzung und, wenn der Anbieter einen `end_session_endpoint` anbietet,
  auch die Sitzung beim Anbieter.
- Sonarr, Radarr und Prowlarr verwenden weiterhin den Integrationsschlüssel. `/api/health` bleibt
  öffentlich.

### Anmeldeformular als Ausweichweg

Das Anmeldeformular bleibt unter `/login` nutzbar, falls es aktiviert ist.
`OIDC_DISABLE_PASSWORD_LOGIN=true` schaltet es ab. Bestehende Passwort-Sitzungen werden abgewiesen,
solange die Variable gesetzt ist. Ohne sie gelten sie bis zu ihrem Ablauf wieder.

Ist die OIDC-Konfiguration unvollständig, nennen Anmeldeseite und Sicherheitseinstellungen den
Fehler. Eine neue Anmeldung ist dann nur mit dem Anmeldeformular möglich.

Fällt der Anbieter aus und ist kein Anmeldeformular aktiviert, `OIDC_ISSUER` entfernen und den
Server neu starten. Oberfläche und APIs sind danach ohne Anmeldung zugänglich, daher vorher die
Erreichbarkeit auf ein vertrauenswürdiges Netz begrenzen.

### Anbieterwechsel und Downgrade

- Nach einem Wechsel des Anbieters oder Clients gelten bestehende Sitzungen bis zu ihrem Ablauf
  weiter. **Sicherheit speichern** meldet alle anderen Sitzungen sofort ab.
- Ältere Versionen ohne OIDC werten diese Einstellungen nicht aus. Vor einem Downgrade das
  Anmeldeformular aktivieren, sonst sind Oberfläche und Integrationsschlüssel ohne Anmeldung
  zugänglich.

## Reverse Proxy

Für Zugriff außerhalb eines vertrauenswürdigen Netzes HTTPS verwenden. Hinter einem Reverse Proxy
`AUTH_PUBLIC_URL` auf den öffentlichen Ursprung setzen, etwa `https://rundfunk.example.com` (ohne
Pfad). Das erlaubt die Prüfung von Browseranfragen und setzt bei HTTPS sichere Sitzungscookies.
`AUTH_COOKIE_SECURE=true` erzwingt sichere Cookies zusätzlich. Der Proxy muss den Hostnamen
weitergeben. Cookies sind HttpOnly und SameSite=Strict; Passwörter und Sitzungstoken werden nicht
im Browserspeicher abgelegt.

### Anmeldeversuche begrenzen

Für öffentlich erreichbare Installationen zusätzlich die Anmeldeversuche am Reverse Proxy pro
tatsächlicher Client-Adresse begrenzen. RundfunkArr reserviert für Passwortprüfungen ein festes
Zwei-Sekunden-Fenster; falsche Passwörter und abgewiesene Versuche verlängern es nicht. Diese
gemeinsame Begrenzung schützt die Rechenkapazität, verhindert aber keine gezielt getaktete
Blockierung neuer Anmeldungen. Bestehende Sitzungen bleiben dabei nutzbar.

Beispiel für [NGINX-Anfragelimits](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html):
Die ersten beiden Direktiven gehören in den `http`-Kontext; den `location`-Block in den vorhandenen
HTTPS-Server integrieren und das Proxy-Ziel anpassen.

```nginx
map $uri $rundfunkarr_login_client {
    default "";
    ~^/api/auth/login/?$ $binary_remote_addr;
}
limit_req_zone $rundfunkarr_login_client zone=rundfunkarr_login:10m rate=5r/m;

location / {
    limit_req zone=rundfunkarr_login burst=5 nodelay;
    limit_req_status 429;
    proxy_set_header Host $http_host;
    proxy_pass http://rundfunkarr:6767;
}
```

Nur Login-Anfragen verbrauchen dieses Limit. Den RundfunkArr-Port von außen ausschließlich über
diesen Proxy erreichbar machen. Ist ein weiterer Proxy oder ein CDN vorgeschaltet, dessen feste
Adressen über
[`set_real_ip_from`](https://nginx.org/en/docs/http/ngx_http_realip_module.html#set_real_ip_from)
als vertrauenswürdig konfigurieren; vom Client gesetzte `X-Forwarded-For`-Werte dürfen keine neuen
Limit-Gruppen erzeugen.
