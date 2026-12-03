# kienzlezeit

![kienzlezeit](kienzlezeit.png)

Lokale RFID-Zeiterfassung für kleine Teams mit M5Stack M5Dial, PHP, Apache und SQLite. Das System läuft ohne Cloud-Zwang im eigenen Netzwerk.

**Aktueller Stand:** 3. Dezember 2026<br>
**Autor:** Dr. Thomas Kienzle

## Versionsstand

| Komponente | Version | Aufgabe |
|---|---:|---|
| `kienzlezeit.php` | 1.6.7 | Mitarbeiter- und Adminoberfläche, Datenmodell und Auswertungen |
| `rfid-scan.php` | 1.3 | produktiver, idempotenter RFID-API-Endpunkt |
| `auslagen/auslagen.php` | 1.1.3 | integrierte Auslagen- und Kilometerverwaltung mit eigener SQLite-Datenbank |
| `installer.sh` | 1.6.9 | GitHub-Bootstrap, Installation, additive Aktualisierung und selbstsigniertes Apache-HTTPS |
| `kienzlezeit-backup-und-restore.sh` | 1.0.1 | eigenständiger Backup-Installer, SSH/SMB einschließlich Gastzugriff, optional verschlüsselte ZIP-Dateien, Cron und Wiederherstellung |
| `kienzlezeit_v1.4.ino` | 1.4 | aktuelle M5Dial-Firmware mit wählbarem HTTP/HTTPS und optimierter Anzeige |

## Funktionsumfang

- Kommen/Gehen per RFID; der Server bestimmt den nächsten Buchungstyp.
- Dauerhafte Idempotenz über `event_id`: Wiederholungen liefern dieselbe Antwort und erzeugen keine Doppelbuchung.
- Mitarbeiter-, Karten- und Terminalverwaltung; mehrere Karten je Mitarbeiter und löschbare Testkarten.
- Passwortloser Mitarbeiterlogin durch kurzes Auflegen der Karte am ausgewählten Terminal.
- Historisierte Sollzeiten mit getrennten Vorgaben für Vormittag und Nachmittag.
- Urlaubs- und Abwesenheitsverwaltung einschließlich Fortbildung und frei definierbarer Arten.
- Öffentliche Teamplanung für aktuelle und zukünftige Wochen; Samstag und Sonntag sind global ein- oder ausblendbar.
- Leere Sollabschnitte entfallen in der Wochenplanung; aktuell Anwesende erscheinen als übersichtliche Kacheln.
- Mitarbeiter-Korrekturanträge, zusätzliche Vertretungsanwesenheiten und administrative Buchungsprüfung.
  Prüfhinweise können mit einer vorbelegten oder frei eingetragenen Tagesarbeitszeit abgeschlossen werden.
  Ein so abgeschlossener alter Tag blockiert anschließend keine neue Buchung am RFID-Terminal.
- Fehlt eine Ausbuchung aus einem Vortag, wird die nächste Terminalbuchung trotzdem gespeichert
  und mit einer sichtbaren Inkonsistenz-Warnung beantwortet.
- Gesamtsalden mit nachvollziehbarem Startsaldo, Urlaub und Krankheit in der Mitarbeiterübersicht.
- Persönliche Übersicht mit Arbeitszeit/Ist-Soll, tagesaktuellem Monatssaldo, Resturlaub und Gesamt-Stunden-Saldo.
- Historisierte Öffnungszeiten als übernehmbare Vorlage für persönliche Sollzeiten.
- Feiertage aller 16 Bundesländer mit dokumentierten Ergänzungen, Änderungen und Deaktivierungen.
- Unveränderliche Rohbuchungen, separate Korrekturen, Auditprotokoll und Monatsabschluss.
- Monatsauswertungen sowie tabellarische PDF- und CSV-Exporte mit Erstellungsdatum, Summen, Urlaub und Gesamtsaldo.
- Stichtagsbezogene Monatsübersicht aller aktiven Mitarbeitenden mit Salden, Urlaub sowie Jahreswerten für Krankheit, Fortbildung und sonstige Abwesenheiten.
- Mehrere gleichberechtigte Admin-Konten mit verpflichtendem Passwortwechsel und revisionssicherer Deaktivierung.
- Verschlüsselte Terminal-Secrets; Terminals können revisionssicher archiviert werden.
- Optional aktivierbare Auslagenverwaltung mit gemeinsamer Anmeldung, historischen Erstattungskonten,
  eigenen Mitarbeiterbelegen und administrativem Genehmigungs-/Bezahlstatus.
- Administrativer Buchhaltungsstatus „Beleg vorhanden“ je Belegposten; die Adminübersicht kennzeichnet
  Vorgänge als vollständig, fehlend oder offen. Antrag und Mitarbeiteransicht enthalten diesen Status nicht.
- Mitarbeiter-Detailansicht ohne QR-Code und mit verbreiterter Belegvorschau; QR-Code und Belegstatus im Web nur für Admins.
- Vollständige Namen von Admin-Konten sind im Adminbereich editierbar und Änderungen werden protokolliert.

## Hardware

Erforderlich sind:

- ein **M5Stack M5Dial** mit integriertem RFID-Leser,
- mindestens eine mit dem M5Dial kompatible RFID-Karte oder ein RFID-Tag,
- ein USB-C-Datenkabel zum Programmieren und eine zuverlässige Stromversorgung,
- ein erreichbares 2,4-GHz-WLAN,
- ein lokaler Debian-/Ubuntu-Server oder Kleinrechner mit Apache.

Im Normalbetrieb genügt ein Terminal. Bei mehreren Terminals wird das gewünschte Gerät beim Kartenlogin ausgewählt.

### Tischgehäuse aus dem 3D-Drucker

Für den M5Dial gibt es zwei Druckvorlagen: das [Standardgehäuse (3MF)](3D-Druck-Gehaeuse/Kienzlezeit_Box.3mf)
und das [Gehäuse mit tiefer Unterschale (3MF)](3D-Druck-Gehaeuse/Tiefe%20Unterschale.3mf).
Die tiefe Unterschale ist für den gemeinsamen Einbau von Gewichten und einem Raspberry Pi Zero gedacht.
Das Foto des geöffneten Gehäuses zeigt zwei große Sechskantmuttern, die dem Terminal einen festen Stand geben.

| M5Dial im fertigen Tischgehäuse | Raspberry Pi Zero | Geöffnetes Gehäuse mit Beschwerung |
| --- | --- | --- |
| [![M5Dial im orangefarbenen Tischgehäuse](docs/terminal-gehaeuse.jpg)](3D-Druck-Geh%C3%A4use.jpeg) | [![Raspberry Pi Zero neben dem M5Dial](docs/terminal-pi-zero.jpg)](rpi-zero.jpg) | [![Zwei Sechskantmuttern in der tiefen Unterschale](docs/terminal-beschwerung.jpg)](Beschwerung.jpeg) |

## Server installieren

### Voraussetzungen

- Debian oder Ubuntu
- auch für den Betrieb auf einem Raspberry Pi geeignet
- Root-Zugriff beziehungsweise `sudo`
- Netzwerkzugriff des M5Dial auf den Webserver
- ein über HTTP oder HTTPS erreichbarer Apache-Endpunkt

Der Installer prüft beziehungsweise installiert nach Bestätigung:

- Apache 2 und `libapache2-mod-php`
- PHP CLI mit PDO/SQLite, `mbstring`, XML, GD und OpenSSL
- OpenSSL-Kommandozeilenprogramm für selbstsignierte HTTPS-Zertifikate
- SQLite 3
- `qrencode` für lokale EPC-/GiroCode-QR-Codes der Auslagenverwaltung

### Installation

Den Bootstrap-Installer direkt aus GitHub laden und ausführen:

```bash
curl -fsSL \
  https://raw.githubusercontent.com/thomaskien/kienzlezeit/main/installer.sh \
  -o installer.sh
chmod +x installer.sh
sudo ./installer.sh
```

Der Installer lädt `kienzlezeit.php`, `rfid-scan.php`, `kienzlezeit.png` und
`auslagen/auslagen.php` selbst aus dem Repository. Für einen festgelegten Release- oder Teststand
kann der Git-Ref beim Aufruf über `KIENZLEZEIT_REF` vorgegeben werden.

Der Installer:

1. installiert auf Wunsch fehlende Pakete,
2. kopiert Webanwendung, API, Auslagenverwaltung und Logo nach `/var/www/html`,
3. legt Daten und Sicherungen unter `/var/lib/kienzlezeit` ab,
4. erzeugt SQLite-Datenbank und Secret-Schlüsseldatei,
5. führt vorhandene Zeit- und Auslagen-Datenbanken additiv auf das aktuelle Schema über,
6. gibt das erste Admin-Übergangspasswort und den ersten Terminal-Key aus,
7. bietet HTTPS mit selbstsigniertem Zertifikat an (Standard: **Ja**) und prüft die lokale TLS-Verbindung.

Anschließend öffnen:

```text
https://SERVER-IP/kienzlezeit.php
```

Beim ersten Adminlogin muss das Übergangspasswort geändert werden. Den ausgegebenen Terminal-Key sicher aufbewahren; er wird in der Firmware benötigt und kann später im Adminbereich angezeigt oder ersetzt werden.

Die genaue Adresse und den SHA-256-Zertifikatsfingerabdruck zeigt der Installer am Ende an.
Bei abgelehnter HTTPS-Einrichtung bleibt die bisherige HTTP-Adresse verfügbar.

### HTTPS mit selbstsigniertem Zertifikat

Installer **1.6.9** fragt alle IP-Adressen beziehungsweise Hostnamen ab, mit denen die Box
aufgerufen wird. Sie werden als **Subject Alternative Names (SAN)** in das Zertifikat eingetragen.
Hostnamen müssen im lokalen Netz bereits auf den Server auflösen; der Installer ändert keine
DNS-Einträge oder IP-Adressen. Keine vollständige URL, keinen Port und keinen Pfad eingeben. Beispiel:

```text
HTTPS jetzt einrichten bzw. vorhandene Einrichtung pruefen? [J/n]
Adresse(n), ohne http(s):// und ohne Pfad: 192.168.1.20 kienzlebox kienzlebox.local
```

- Apache erhält einen eigenen HTTPS-VirtualHost auf **Port 443**, mit mindestens TLS 1.2
  (TLS 1.3, sofern von Apache unterstützt; ältere Protokolle sind abgeschaltet).
- **HTTP bleibt ohne Weiterleitung erreichbar**, damit vorhandene M5Dial-Einstellungen weiter funktionieren.
  Für Browseranmeldung, Passwortänderung und Personaldaten ausdrücklich die HTTPS-Adresse verwenden.
- Das selbstsignierte RSA-Zertifikat ist **365 Tage** gültig. Firefox vertraut ihm zunächst nicht:
  Adresse und angezeigten **SHA-256-Fingerabdruck** vergleichen und anschließend über „Erweitert“
  eine Ausnahme für diesen eigenen Server bestätigen. Die Warnung wird nicht global abgeschaltet.
- Bei erneutem Installerlauf werden vorhandenes Zertifikat und Adressen standardmäßig beibehalten.
  Für andere Adressen oder eine Erneuerung die Frage nach dem Beibehalten mit **Nein** beantworten.
  Bei weniger als 30 Tagen Restlaufzeit wird gewarnt. Es gibt keine automatische Zertifikatserneuerung;
  nach einer Erneuerung muss dem neuen Zertifikat im Browser erneut vertraut werden.
- Zertifikate und private Schlüssel liegen außerhalb des Webverzeichnisses unter
  `/etc/kienzlezeit/tls/`. Der private Schlüssel ist nur für root lesbar. Frühere Zertifikatsstände
  bleiben erhalten; `/etc/kienzlezeit/tls/active` benennt den aktuellen Stand.
- Die verwaltete Site heißt `/etc/apache2/sites-available/kienzlezeit-ssl.conf`.
  Eine dort vorhandene fremde Konfiguration wird nicht überschrieben. Andere Sites bleiben erhalten.
  Bei einem fehlgeschlagenen Apache-/TLS-Test nimmt der Installer seine Site-/SSL-Moduländerungen zurück.
- Falls bereits andere HTTPS-Sites auf Port 443 existieren, muss die angegebene Adresse zur richtigen
  Site führen. Der lokale Test erkennt ein falsches Standardzertifikat; bestehende Sites werden
  dabei nicht deaktiviert. Eine Firewall muss Port 443 im gewünschten lokalen Netz zulassen;
  der Installer ändert keine Firewallregeln.

Bei einer Neuinstallation nach Serverausfall wird HTTPS erneut eingerichtet. Die Datensicherung
enthält bewusst keine Apache-Zertifikate; Browser müssen dem neuen Zertifikat gegebenenfalls erneut
vertrauen. Die unabhängig gesicherte Terminal-Schlüsseldatei ist **kein** HTTPS-Zertifikat.

Firmware 1.4 kann den ausgegebenen HTTPS-RFID-Endpunkt verwenden und akzeptiert auch selbstsignierte
Zertifikate. Bestehende HTTP-URLs und Firmware-Zugangsdaten werden vom Installer nicht verändert.

Tests für die HTTPS-Erweiterung:

```bash
bash -n installer.sh
python3 -m unittest discover -s tests -p 'test_installer_https.py' -v
```

Die Tests erzeugen ausschließlich temporäre Zertifikate und Konfigurationen. Debian-Dienstverwaltung
wird simuliert; wenn lokal verfügbar, prüft ein separater Apache auf unprivilegierten Testports
zusätzlich echte HTTPS-Verbindungen mit Zertifikatsprüfung und den weiter verfügbaren HTTP-Zugang.

### Auslagenverwaltung aktivieren

Die Auslagenverwaltung ist nach einer Neuinstallation zunächst deaktiviert. Ein Admin aktiviert sie unter
**Administration → Einstellungen → Auslagenverwaltung aktivieren**. Erst dann erscheinen die Menüpunkte
für Admins und Mitarbeitende; direkte Aufrufe sind bei deaktivierter Funktion ebenfalls gesperrt.

Mitarbeitende hinterlegen ihr eigenes Erstattungskonto, reichen Belege oder Kilometer ein und können nur
ihre eigenen Vorgänge ansehen und drucken. Kontoänderungen werden historisiert; jeder Vorgang behält den
beim Einreichen gültigen Namen, die IBAN und BIC als unveränderlichen Schnappschuss. Admins bearbeiten den
Status `Eingereicht → Genehmigt → Bezahlt` beziehungsweise lehnen oder stornieren mit Dokumentation.
Vorhandene Auslagen-Altdaten werden nicht automatisch anhand von Namen zugeordnet.

## M5Dial mit der Arduino IDE einrichten

### 1. Arduino IDE und Boardpaket

1. Arduino IDE 2.x installieren.
2. Unter **Datei/Arduino IDE → Einstellungen → Zusätzliche Boardverwalter-URLs** eintragen:

   ```text
   https://static-cdn.m5stack.com/resource/arduino/package_m5stack_index.json
   ```

3. In der Boardverwaltung nach **M5Stack** suchen und das aktuelle stabile Paket installieren.
4. Unter **Werkzeuge → Board → M5Stack → M5Dial** das Board auswählen.

Offizielle Anleitung: [M5Stack Boardverwaltung](https://docs.m5stack.com/en/arduino/arduino_board)

### 2. Bibliotheken installieren

Über **Werkzeuge → Bibliotheken verwalten** installieren:

- **M5Dial** von M5Stack; angebotene Abhängigkeiten wie M5Unified/M5GFX mitinstallieren,
- **ArduinoJson** von Benoit Blanchon.

`WiFi`, `HTTPClient`, `WiFiClientSecure` und `esp_system` sind Bestandteil des installierten ESP32-/M5Stack-Boardpakets. Eine separate Installation ist nicht erforderlich.

Offizielle M5Dial-Anleitung: [M5Dial kompilieren und hochladen](https://docs.m5stack.com/en/arduino/m5dial/program)

### 3. Firmware konfigurieren

`kienzlezeit_v1.4.ino` im Projektstamm öffnen und im Konfigurationsabschnitt anpassen:

```cpp
static const char *WIFI_SSID     = "MEIN-WLAN";
static const char *WIFI_PASSWORD = "MEIN-WLAN-PASSWORT";

static const char *DEVICE_HOSTNAME = "zeiterfassung-eingang";
static const char *TERMINAL_ID     = "eingang-1";
static const char *TERMINAL_KEY    = "KEY_AUS_INSTALLER_ODER_ADMINBEREICH";

static const char *API_URL =
  "https://SERVER-IP/rfid-scan.php";
```

Wichtig:

- `TERMINAL_ID` und `TERMINAL_KEY` müssen exakt mit dem Terminal im Adminbereich übereinstimmen.
- Bei einer Installation in einem Unterverzeichnis muss `API_URL` entsprechend ergänzt werden.
- Firmware 1.4 wählt das Protokoll anhand der `API_URL`: `https://` verwendet TLS, `http://` bleibt wahlweise möglich. Es gibt keinen automatischen Rückfall zwischen beiden Protokollen.
- Alle Serverzertifikate werden bewusst akzeptiert. Das schützt vor passivem Mitlesen, authentifiziert aber den Server nicht gegen aktive Man-in-the-Middle-Angriffe. Diese Einschränkung ist für das vorgesehene kontrollierte lokale Netz ausdrücklich akzeptiert.

### 4. Kompilieren und hochladen

1. M5Dial per USB-C-Datenkabel verbinden.
2. Unter **Werkzeuge → Port** den passenden Anschluss wählen.
3. Sketch prüfen und hochladen.
4. Falls das Gerät nicht erkannt wird: G0-Taste auf der Rückseite gedrückt halten, USB-C verbinden und G0 wieder loslassen, um den Downloadmodus zu aktivieren.
5. Optional den seriellen Monitor zur Kontrolle der WLAN- und Servermeldungen öffnen.

Nach erfolgreicher WLAN-Verbindung zeigt das M5Dial kurz seine IP-Adresse und wechselt anschließend in die RFID-Bereitschaft.

## Erster Funktionstest

1. Im Adminbereich prüfen, ob `eingang-1` aktiv ist.
2. Terminal-ID und Secret in der Firmware eintragen und Firmware hochladen.
3. Eine der mitgelieferten Testkarten verwenden:

   - `E9-4A-2C-83`
   - `15-38-E4-3D`
   - `04-3F-32-6A-EC-6B-80`

4. Die erwartete Textausgabe kann unter **Karten** im Adminbereich angepasst werden.
5. Danach Mitarbeiter anlegen, Sollzeiten hinterlegen und eine echte Karte registrieren.

## Daten und Sicherheit

- Datenbank: `/var/lib/kienzlezeit/kienzlezeit.sqlite`
- Auslagen-Datenbank: `/var/lib/kienzlezeit/auslagen.sqlite`
- Terminal-Secret-Schlüssel: `/var/lib/kienzlezeit/terminal-secret.key`
- Installer-Sicherungen: `/var/lib/kienzlezeit/backups/`
- Die Anwendung ist für den lokalen Betrieb konzipiert.
- Firmware 1.4 kann die Terminalkommunikation per HTTPS verschlüsseln, ohne das Serverzertifikat zu prüfen; HTTP bleibt bewusst konfigurierbar.
- Rohbuchungen werden nicht gelöscht oder überschrieben; Änderungen erfolgen über dokumentierte Korrekturen.

### Datensicherung

**Bei Nutzung als Zeiterfassung sind regelmäßige Backups dringend empfohlen.** Die Sicherung, die der Installer vor einer Aktualisierung erzeugt, ersetzt kein laufendes Backupkonzept.

Das eigenständige Programm **`kienzlezeit-backup-und-restore.sh` v1.0.1** installiert fehlende
Voraussetzungen selbst. Es sichert beide Datenbanken (Auslagen, sofern vorhanden), die
Terminal-Schlüsseldatei und ein Manifest mit Versionen und SHA-256-Prüfsummen.
Die Anwendungs- und Firmwareversionen bleiben davon unabhängig.

```bash
curl -fsSL \
  https://raw.githubusercontent.com/thomaskien/kienzlezeit/main/kienzlezeit-backup-und-restore.sh \
  -o kienzlezeit-backup-und-restore.sh
sudo bash kienzlezeit-backup-und-restore.sh
```

**Startbildschirm – Beispiel:**

```text
kienzlezeit – Backup und Wiederherstellung v1.0.1
von Dr. Thomas Kienzle

Voraussetzungen geprueft. Fehlende Pakete wurden installiert.

  1  Speicherort einrichten oder aendern
  2  Automatische Sicherung einrichten
  3  Jetzt sichern
  4  Sicherung wiederherstellen
  5  Verbindung und Sicherungsstatus pruefen
  6  Automatische Sicherung deaktivieren
  0  Beenden

Auswahl:
```

- **Ziel:** SSH/SFTP mit eigenem Schlüssel und geprüftem Serverfingerabdruck oder SMB-Freigabe.
  Bei SMB ist die Anmeldung mit Benutzer/Passwort oder als Gast ohne Passwort wählbar;
  das NAS muss Gastzugriff mit Schreibrechten erlauben.
- **Passwortschutz:** optional AES-256-ZIP; das Passwort separat aufbewahren. Es wird für
  unbeaufsichtigte Sicherungen root-geschützt außerhalb des Webverzeichnisses gespeichert.
- **Aufbewahrung:** 30 Tage täglich; pro abgeschlossener Kalenderwoche bleibt eine
  geprüfte Sicherung dauerhaft erhalten. Wochenbackups werden niemals automatisch gelöscht.
- **Übertragung:** lokal erstellen und prüfen, zum Ziel übertragen und zurücklesen/vergleichen.
  Bei Fehlern bleiben ausstehende Archive lokal erhalten; Cron versucht es stündlich erneut.
- **Restore nach Neuinstallation:** zuerst `installer.sh`, danach Backup-Programm starten,
  unter **1** den Speicherort konfigurieren, unter **4** wiederherstellen und erst danach
  unter **2** automatische Backups aktivieren. Vor Aktivierung läuft keine Bereinigung.

**Ein Restore ersetzt den gesamten Datenstand.** Spätere Buchungen werden nicht übernommen.
Dabei wird Apache kurz gestoppt, auch andere dort gehostete Seiten sind kurz nicht erreichbar.
Das Programm legt vorher eine geschützte lokale Rückfallsicherung an. Backups ersetzen keine
vollständige Systemsicherung; Programmdateien und Apache-Konfiguration installiert `installer.sh`.

[Ausführliche Anleitung, Voraussetzungen, Speicherpfade und Fehlerbehandlung](docs/BACKUP_RESTORE.md).
Eine Wiederherstellung mit dem eigenen Zielsystem sollte vor dem Produktivbetrieb getestet werden.

## Vorbereitung für GitHub

Vor der Veröffentlichung müssen insbesondere folgende Punkte geprüft werden:

- keine realen WLAN-Zugangsdaten, IP-Adressen oder Terminal-Secrets einchecken,
- SQLite-Dateien, WAL-/SHM-Dateien, Sicherungen und `terminal-secret.key` ausschließen,
- Test- und Produktivkonfiguration klar trennen,
- Beitragsregeln festlegen,
- die vom Installer eingerichtete HTTPS-Adresse auf dem Zielserver und den HTTPS-Modus des Terminals Ende-zu-Ende testen; HTTP bleibt als optionale Betriebsart erhalten.

Die produktive Datenbank und alle Schlüsseldateien gehören niemals in das Repository.

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE).
