# ViewYork Media: Mac-Setup

Richtet einen neuen Mac im ViewYork-Standard ein: Programme, Dock, Finder-Leisten, aktive Ecken, Screenshots (eigener Ordner), Scrollrichtung, Hintergrund- und Profilbild. Am Ende übergibt das Skript den Onboarding-Auftrag an Claude in Chrome.

Das Setup besteht aus **zwei Durchläufen**. Dazwischen liegen ein paar Handgriffe in Chrome.

## Vorher

- Einrichtungsassistent von macOS durchlaufen, lokales Benutzerkonto der neuen Person anlegen.
- Am eigenen Mac: Google-Konto in der Organisationseinheit Onboarding-Test anlegen, Keeper- und Claude-Einladung senden, die drei Firmenkalender für die Person freigeben.

## Erster Durchlauf: Mac einrichten

Terminal öffnen und diese Zeile einfügen. Vor dem Start den Gerätenamen am Ende anpassen (Schema `VYM-Gebäude`):

```
curl -fsSLo ~/setup.sh https://raw.githubusercontent.com/york-cloud/vym-mac-setup/main/setup.sh && zsh ~/setup.sh --name VYM-Chrysler
```

Das Skript installiert die Programme und setzt alle Einstellungen. Es fragt ein- bis zweimal nach dem Mac-Passwort und endet mit einem Bericht und der Liste der nächsten Schritte.

## Zwischen den Durchläufen: von Hand

1. Einmal ab- und wieder anmelden (Scrollrichtung und Profilbild greifen dann).
2. Chrome öffnen und mit dem neuen ViewYork-Konto anmelden. Erweiterungen und Google-Web-Apps kommen per Richtlinie.
3. Gmail in Chrome öffnen, dann über das Menü mit den drei Punkten "Streamen, speichern und teilen" und "Verknüpfung erstellen" wählen, dabei "In Fenster öffnen" anhaken. Gmail kommt als einzige Web-App nicht von selbst.
4. Claude-Einladung annehmen und die Claude-Erweiterung in Chrome anmelden.

## Zweiter Durchlauf: Dock und Claude-Auftrag

```
zsh ~/setup.sh --dock
```

Das Skript baut das Dock mit Ordio, awork, Gmail, Docs, Tabellen, Präsentationen und Kalender fertig. Dock-Reihenfolge: Claude, Google Drive, Ordio, awork, Notion, Chrome, Safari, Gmail, Slack, Docs, Tabellen, Präsentationen, Kalender, Systemeinstellungen, Programme, App Store. Ist das Dock vollständig, legt es den Onboarding-Auftrag für Claude in die Zwischenablage, holt Chrome nach vorn und zeigt an, was zu tun ist: Claude-Symbol in Chrome anklicken, mit Command und V einfügen, Enter. Claude erledigt dann Gmail-Ansicht, Kalender-Prüfung, Notion, Slack und das Anpinnen der Projekte und berichtet am Ende.

Fehlt noch eine App im Dock (Gmail, Ordio oder awork), sagt das Skript, was nachzuholen ist: Seite in Chrome öffnen, "Verknüpfung erstellen", als Namen genau Gmail, Ordio bzw. awork eintragen. Danach den zweiten Durchlauf einfach wiederholen.

## Weitere Befehle

Den Onboarding-Auftrag erneut in die Zwischenablage legen:

```
zsh ~/setup.sh --auftrag
```

Liegt auf dem Mac noch eine ältere Fassung des Skripts, lädt diese Zeile die aktuelle und startet den zweiten Durchlauf:

```
curl -fsSLo ~/setup.sh https://raw.githubusercontent.com/york-cloud/vym-mac-setup/main/setup.sh && zsh ~/setup.sh --dock
```

## Inhalt

- `setup.sh`: das Skript. Der ViewYork-Standard (Programme, Dock-Größe, Finder, aktive Ecken) steht oben im Abschnitt Einstellungen, der Onboarding-Auftrag für Claude im Abschnitt Onboarding-Auftrag.
- `assets/vym-hintergrund.png`: Hintergrundbild, 3456 x 2234 Pixel.
- `assets/vym-profilbild.png`: Profilbild für das Benutzerkonto.

## Hinweise

- Von Hand bleiben: Ordner Screenshots in die Finder-Seitenleiste ziehen, automatische Helligkeit aus, Widgets, Standardbrowser. Das Skript nennt diese Punkte am Ende des ersten Durchlaufs.
- Das Skript enthält keine Passwörter und meldet niemanden an.
- Es kann beliebig oft laufen, bereits Installiertes wird übersprungen.
- Protokoll auf dem Mac: `~/Library/Logs/vym-mac-setup.log`
- Gerätenamen folgen dem Schema `VYM-Gebäude` (Gebäude in New York), die Vergabe steht in der Inventarliste in Notion.
