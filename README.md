# Werkende videospeler in Minecraft

Met deze plugin kun je video's, streams en afbeeldingen in Minecraft weergeven. De verwerking van video's en streams draait in een aparte thread; de haalbare FPS hangt dus af van de beschikbare serverhardware.

Bij mij werkt video afspelen op **20 FPS** met `/setres 300 300 20`: een scherm van **300 × 300 blokken**.

## Audio

Audio werkt. Bij het verwerken van een video extraheert de plugin de audiotrack naar OGG, maakt een resourcepack aan en laat spelers dit laden. Zodra het resourcepack geladen is, kan de video met geluid worden gestart. De resourcepackserver draait standaard op poort `8080`.

## Commando's

| Commando | Beschrijving |
| --- | --- |
| `/processvideo <bestand.mp4 of URL>` | Laadt een lokale video uit `plugins/videos` of downloadt een video vanaf een URL, past deze aan de ingestelde resolutie aan en bereidt de audio voor. |
| `/playvideo` | Start de voorbereide video nadat het resourcepack is geladen. Spelers krijgen hiervoor ook een klikbare melding. |
| `/stopvideo` | Stopt de huidige video en het bijbehorende geluid voor alle online spelers. |
| `/processimage <URL>` | Downloadt en plaatst een afbeelding op de locatie van de speler. |
| `/undoimage` | Verwijdert het laatst geplaatste afbeeldingsscherm. |
| `/processstream` | Start het afspelen van frames uit de map `stream_output`. |
| `/setres <breedte> <hoogte> <fps>` | Stelt de maximale breedte, hoogte en FPS in. Alleen een FPS-wijziging wordt tijdens het afspelen direct toegepast; resolutiewijzigingen gelden bij een nieuw verwerkte video of afbeelding. |

## Gebruik

1. Plaats een MP4-bestand in `plugins/videos`, of zorg dat je een directe video-URL hebt.
2. Stel eventueel de resolutie en framerate in, bijvoorbeeld: `/setres 300 300 20`.
3. Voer `/processvideo <bestand.mp4 of URL>` uit op de plek waar het scherm moet komen.
4. Accepteer het resourcepack wanneer Minecraft daarom vraagt.
5. Gebruik `/playvideo` of klik op de melding om de video met audio te starten.

## Bouwen

1. Kloon deze repository.
2. Bouw de plugin met Maven en geef je platform door, bijvoorbeeld:

   ```sh
   mvn package -Djavacpp.platform=linux-x86_64
   ```

   Bekijk voor andere platformwaarden de [JavaCPP-presets-downloads](https://github.com/bytedeco/javacpp-presets#downloads).

## Installeren

1. Zet een Paper- of Spigot-server op.
2. Download de plugin uit de [releases](https://github.com/DarkSavci/minecraft-video-player/releases), of bouw zelf een JAR.
3. Plaats de JAR in de map `plugins` van je server.
4. Start de server. De plugin is ingesteld voor Minecraft/Paper API 1.19; gebruik met andere versies is niet getest.

## Nog te doen

- [ ] Configuratiebestand toevoegen voor maximale FPS en resolutie.
