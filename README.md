# AutoUpdater - Docker V1.0

<br>

Hier erstellen wir unseren Auto Updater für unsere Docker Container.

Ich lasse jeden Container in einem eigenen Proxmox Container laufen, deshalb muss man das Script in jedem davon installieren.

Alle Befehle laufen als root. Mit einem normalen Benutzer vorher `sudo -i` eingeben.

<br>

## Schritt 1, Installieren:

Den ganzen Block kopieren und in die Konsole einfügen. Eine ältere Version wird dabei ersetzt, der gespeicherte Pfad bleibt erhalten.

```shellscript
apt update && apt install -y dialog curl

curl -fsSL -o /usr/local/bin/update-software https://raw.githubusercontent.com/killogamer66/docker-autoupdater/main/update-software
chmod 755 /usr/local/bin/update-software
bash -n /usr/local/bin/update-software && echo "Installation OK"
```

<br>

## Schritt 2, Benutzen 🎯

```shellscript
update-software
```

Der Ordner wird nach dem ersten Mal gespeichert. Logs liegen in `/var/log/docker-update/`, die letzten 10 bleiben erhalten.

<br>

## Optional, Automatisch per Cron:

Vorher einmal `update-software` normal starten, damit der Pfad gespeichert ist. Dieses Beispiel läuft jeden Sonntag um 4:30 Uhr:

```shellscript
echo '30 4 * * 0 root /usr/local/bin/update-software --auto >/dev/null 2>&1' > /etc/cron.d/update-software
```

* Die Uhrzeit richtet sich nach der Zeitzone des Containers (`timedatectl`).
* Das Proxmox-Backup sollte vorher laufen.
* Bei Fehlern kommt keine Nachricht, sie stehen nur im Log.
* Bei wichtigen Diensten wie Vaultwarden oder Paperless lieber von Hand updaten und vorher die Release Notes lesen.

Wieder ausschalten:

```shellscript
rm /etc/cron.d/update-software
```

<br>

## Wenn nach einem Update etwas kaputt ist:

Das vorherige Image wird bei jedem Update gesichert. Es bleibt erhalten, solange du beim Aufräumen "Nein" wählst:

```shellscript
docker image ls docker-updater-alt
```

In der Compose-Datei bei `image:` vorübergehend `docker-updater-alt:CONTAINERNAME` eintragen, dann im selben Ordner:

```shellscript
docker compose up -d
```

Achtung: Hat die neue Version schon ihre Datenbank umgebaut, reicht das alte Image nicht. Dann das Proxmox-Backup zurückspielen.

<br>

## Deinstallieren:

Deine Docker-Container und ihre Daten bleiben dabei unberührt.

Ist es installiert?

```shellscript
command -v update-software || echo "nicht installiert"
```

Neue Version:

```shellscript
update-software --uninstall
```

Alte Version (kennt `--uninstall` noch nicht):

```shellscript
rm -f /usr/local/bin/update-software ~/.config/docker-compose-update.conf /tmp/docker-update-*.log
```

Falls du `dialog` sonst nicht brauchst:

```shellscript
apt remove dialog
```

<br>

## Lizenz

[MIT](LICENSE): Jeder darf das Tool frei nutzen, ändern und weitergeben. Die Nutzung erfolgt auf eigene Gefahr, mach vorher ein Backup.
