# Server im ELECTRON Client eintragen

Öffentliche Minecraft-Server erscheinen im ELECTRON Launcher unter **Server → Entdecken** – mit Live-Spielerzahl, Verlauf, Trend und Bewertungen.

## So geht's

1. **Eintrag per Pull Request:** Lege in diesem Ordner eine Datei `servers/<id>.json` an. `<id>` ist frei wählbar: Kleinbuchstaben, Ziffern und `-`, 2–40 Zeichen.

   ```json
   {
     "name": "Blockwelt",
     "address": "play.blockwelt.de",
     "modes": ["Survival", "CityBuild"],
     "lang": ["DE"],
     "description": "Kurzer Text, höchstens 240 Zeichen"
   }
   ```

   - `name`: höchstens 40 Zeichen
   - `address`: Domain des Servers, optional mit Port (`play.example.net:25566`), keine IP-Adressen
   - `modes`: bis zu 4 Spielmodi
   - `lang`: bis zu 4 Sprachkürzel

2. **Besitz nachweisen:** Setze bei deiner Domain diesen DNS-TXT-Eintrag:

   ```
   _electron-client.play.blockwelt.de   TXT   "electron-client-verify=blockwelt"
   ```

   Nur wer die Domain verwaltet, kann diesen Eintrag setzen. So kann niemand fremde Server eintragen.

3. **Fertig:** Der ELECTRON-Server liest diesen Ordner alle 30 Minuten. Ist der TXT-Eintrag gültig und der Server erreichbar, erscheint er im Launcher mit dem Häkchen „bestätigt“. Wer die Datei wieder löscht, wird ausgetragen.

Ob ein Server zusätzlich unter **Empfohlen** erscheint, entscheidet das ELECTRON-Team.

## Regeln

- Nur Server, die du selbst betreibst
- Keine irreführenden Namen und keine Kopien anderer Netzwerke
- Die Beschreibung muss stimmen; Werbung für Echtgeld-Vorteile ist nicht erlaubt
