# ViewYork Media: Mac-Setup

Richtet einen neuen Mac im ViewYork-Standard ein: Programme, Dock, Finder-Leisten, aktive Ecken, Screenshots (eigener Ordner), Scrollrichtung, Hintergrund- und Profilbild.

## Start auf dem neuen Mac

Terminal öffnen und diese Zeile einfügen (Gerätename anpassen):

```
curl -fsSLo ~/setup.sh https://raw.githubusercontent.com/york-cloud/vym-mac-setup/main/setup.sh && zsh ~/setup.sh --name "VYM-Chrysler"
```

Nach der Chrome-Anmeldung zuerst Gmail in Chrome öffnen und über das Menü mit den drei Punkten "Streamen, speichern und teilen", "Verknüpfung erstellen" wählen ("In Fenster öffnen" anhaken). Gmail kommt als einzige Web-App nicht von selbst. Dann das Dock vervollständigen:

```
zsh ~/setup.sh --dock
```

Ist das Dock vollständig, legt das Skript den Onboarding-Auftrag für Claude in die Zwischenablage und sagt, wo er einzufügen ist (Claude-Symbol in Chrome). Den Auftrag erneut holen:

```
zsh ~/setup.sh --auftrag
```

Liegt auf dem Mac noch eine ältere Fassung des Skripts, diese Zeile nutzen. Sie lädt die aktuelle Fassung und startet den Dock-Durchlauf:

```
curl -fsSLo ~/setup.sh https://raw.githubusercontent.com/york-cloud/vym-mac-setup/main/setup.sh && zsh ~/setup.sh --dock
```

## Inhalt

- `setup.sh`: das Skript. Der ViewYork-Standard (Programme, Dock-Größe, Finder, aktive Ecken) steht oben im Abschnitt Einstellungen, der Onboarding-Auftrag für Claude im Abschnitt Onboarding-Auftrag.
- `assets/vym-hintergrund.png`: Hintergrundbild, 3456 x 2234 Pixel.
- `assets/vym-profilbild.png`: Profilbild für das Benutzerkonto.

## Hinweise

- Von Hand bleiben: Ordner Screenshots in die Finder-Seitenleiste ziehen, automatische Helligkeit aus, Widgets, Standardbrowser. Das Skript nennt diese Punkte am Ende.
- Das Skript enthält keine Passwörter und meldet niemanden an.
- Es kann beliebig oft laufen, bereits Installiertes wird übersprungen.
- Protokoll auf dem Mac: `~/Library/Logs/vym-mac-setup.log`
- Gerätenamen folgen dem Schema `VYM-Gebäude` (Gebäude in New York), die Vergabe steht in der Inventarliste in Notion.
