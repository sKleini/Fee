# Fee

Periode, Eisprung und Zyklus im Blick, ohne Werbung und ohne Konto.

Verteilpunkt der Android-App **Fee**. Hier liegt immer nur die aktuelle
Fassung – die App lädt sie für ihr Selbst-Update von
`fee.apk` und fragt vorher `fee-version.txt` ab.

**Herunterladen:** [fee.apk](https://github.com/sKleini/Fee/raw/main/fee.apk)

Dieses Repo wird bei jedem Release automatisch neu aufgesetzt; bitte
nichts von Hand ändern.

## Datenschutzerklärung

Diese Datenschutzerklärung gilt für die Android-App „Fee“ (Paket `de.skleini.fee`). Stand: 21. Dezember 2026.

Fee verarbeitet **Gesundheitsdaten** (Periode, Eisprung, Symptome, Sex, Schwangerschaften). Sie hat
kein Konto und keinen eigenen Server. Es gibt keine Werbung, keine Nutzungsstatistik und keine
Absturzberichte – der Entwickler bekommt keine Daten.

**Auf dem Gerät.** Alle Einträge liegen in einer Datei im App-Speicher. Die Android-Sicherung nimmt sie auf; sie ist
Ende-zu-Ende-verschlüsselt, wenn das Handy eine Bildschirmsperre hat, sonst nicht. Zugänge für
Partner-Abgleich und Alexa liegen mit einem Schlüssel aus dem Android-Keystore verschlüsselt und
**nicht** in der Sicherung.

**Was das Gerät verlässt:**

| Gegenstelle | Was | Wann |
|---|---|---|
| GitHub (öffentliches Repo `sKleini/Fee`) | nur die Anfrage selbst (IP-Adresse, Zeitpunkt) | Update-Prüfung beim Start und von Hand |
| WebDAV-Speicher, vorgesehen [mydrive.ch](https://www.mydrive.ch) | alle Daten – aber **Ende-zu-Ende-verschlüsselt** (AES-256-GCM); der Speicher sieht nur Dateiname, Größe und Zeitpunkt | nur, wenn der Partner-Abgleich eingerichtet ist |
| Eigene Vercel-App (`wol-alexa-control`) | nur die Termine für Alexa: erwarteter Beginn der nächsten und Beginn der letzten Periode, übliche Dauer, die beiden erwarteten Eisprünge; in einer Schwangerschaft nichts | nur, wenn unter *Einstellungen → Alexa* eingerichtet; *Verbindung trennen* löscht die Meldung |

Für den Alexa-Weg gilt: Die Vercel-App betreibt, wer Fee einrichtet, nicht der Entwickler. Was sie
gemeldet bekommt, kann Alexa jedem im Raum vorlesen.

Der QR-Code für den Partner wird mit dem Scanner der Google-Play-Dienste gelesen; das geschieht
auf dem Gerät, Fee braucht dafür keine Kamera-Berechtigung.

### Speicherdauer und Löschung

- **Auf dem Gerät:** bis Sie Einträge löschen, „Daten löschen“ wählen oder Fee deinstallieren.
  Exportdateien liegen, wo Sie sie gespeichert haben.
- **Partner-Abgleich:** *Abgleich beenden* trennt dieses Handy, *Online-Datei löschen* entfernt
  die verschlüsselte Datei vom WebDAV-Speicher.
- **Alexa:** *Verbindung trennen* überschreibt die Meldung auf der Vercel-App mit einer leeren.
- **Android-Sicherung:** verwaltet Google; sie lässt sich in den Android-Einstellungen löschen.

**Gesundheitsdaten** verlassen das Gerät nur über die Android-Sicherung, verschlüsselt über den
Partner-Abgleich oder im knappen Umfang der Alexa-Meldung – die beiden letzten nur, wenn Sie sie
einrichten. Rechtsgrundlage ist dafür Ihre ausdrückliche Einwilligung (Art. 9 Abs. 2 lit. a
DSGVO), die Sie durch Abschalten bzw. Trennen jederzeit widerrufen.

### Verantwortlicher

Stefan Kleini\
E-Mail: [kleini@gfbbb.de](mailto:kleini@gfbbb.de)

An diese Adresse gehen auch alle Fragen zum Datenschutz und Anträge zu den unten genannten
Rechten.

### Grundsätze

- Die App braucht **kein Konto beim Entwickler**, und der Entwickler betreibt für sie **keinen
  Server**. Daten, die die App verarbeitet, erreichen ihn nicht.
- Es gibt **keine Werbung**, **keine Nutzungsstatistik**, **kein Tracking** und **keine
  Absturzberichte**. Daten werden nicht verkauft.
- Die App schickt Daten nur an die oben in der Tabelle genannten Gegenstellen und nur für die dort
  genannten Zwecke.

### Rechtsgrundlagen

Soweit dabei personenbezogene Daten verarbeitet werden, geschieht das

- zur Bereitstellung der Funktion, die Sie in der App aufrufen (Art. 6 Abs. 1 lit. b DSGVO),
- für die Update-Prüfung auf Grundlage des berechtigten Interesses, Sicherheitskorrekturen schnell
  auszuliefern (Art. 6 Abs. 1 lit. f DSGVO),
- bei Diensten, die Sie selbst einschalten oder einrichten, auf Grundlage Ihrer Einwilligung
  (Art. 6 Abs. 1 lit. a DSGVO); sie lässt sich jederzeit durch Abschalten widerrufen.

Wo die App Daten über andere Personen verarbeitet – etwa Kontakte aus Ihrem Telefonbuch –,
entscheiden Sie, was Sie eintragen und welche Dienste Sie dafür nutzen.

### Datensicherheit

- Verbindungen ins Internet laufen verschlüsselt (HTTPS bzw. beim VPN IPsec).
- Zugangsdaten speichert die App, wo oben angegeben, verschlüsselt mit einem Schlüssel aus dem
  Android-Keystore, der das Gerät nicht verlässt.
- Was auf dem Gerät liegt, schützt Android vor anderen Apps. Eine Bildschirmsperre schützt es vor
  fremdem Zugriff und verschlüsselt außerdem die Android-Sicherung Ende-zu-Ende.

### Dienste anderer Anbieter

Für die oben genannten Gegenstellen gelten deren eigene Datenschutzbestimmungen. Einige Anbieter
sitzen außerhalb der EU, etwa GitHub und Google in den USA; dorthin gelangen bei ihrer Nutzung
mindestens IP-Adresse und Zeitpunkt der Anfrage.

### Speicherdauer und Löschung – allgemein

Was die App auf dem Gerät speichert, bleibt dort, bis Sie es in der App löschen, die App-Daten in
den Android-Einstellungen löschen oder die App deinstallieren. Was bei einem anderen Anbieter
liegt (etwa im Google-Konto), löschen Sie dort; die Einzelheiten je App stehen oben.

### Ihre Rechte

Sie haben das Recht auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16), Löschung (Art. 17),
Einschränkung der Verarbeitung (Art. 18), Datenübertragbarkeit (Art. 20) und Widerspruch
(Art. 21) sowie das Recht, eine Einwilligung jederzeit zu widerrufen (Art. 7 Abs. 3). Weil der
Entwickler keine Daten aus der App erhält, liegen sie in aller Regel nur auf Ihrem Gerät oder bei
den genannten Anbietern; dort üben Sie diese Rechte am einfachsten selbst aus.

Sie können sich außerdem bei einer Datenschutz-Aufsichtsbehörde beschweren (Art. 77 DSGVO),
etwa bei der Behörde Ihres Bundeslandes.

### Änderungen

Diese Erklärung wird mit der App gepflegt. Die jeweils gültige Fassung steht in diesem Repo; das
Datum „Stand“ oben nennt die letzte Änderung.
