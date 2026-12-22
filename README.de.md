<img src="images/icon.png" width="160" alt="Symbol von Assistant TV">

# Assistant TV

**Dein Home Assistant auf dem Apple TV.** Das ist die Supportseite mit Hilfe und kleinen Beispielen. [English version](README.md)

![Startseite der Demo](images/home.jpg)

> Die App ist noch nicht im App Store erhältlich. Der Quellcode ist nicht Teil dieses Repositorys.

## Erste Schritte

1. Öffne Assistant TV. Die App sucht Home Assistant in deinem Heimnetz.
2. Scanne den QR-Code mit dem Handy und melde dich auf der Seite deines eigenen Home Assistant an. Das Handy muss im selben Netz sein wie der Apple TV.
3. Fertig. Die App baut das Dashboard aus deinen Etagen, Bereichen und Geräten.

Kein Home Assistant zur Hand? Wähle auf der Anmeldeseite **Demo ansehen**.

**Tipp:** Ordne in Home Assistant deine Geräte den Bereichen und die Bereiche den Etagen zu. Mehr braucht die App für ein aufgeräumtes Dashboard nicht.

## Festlegen, was angezeigt wird

Am Fernseher: Halte die Auswahltaste auf einer Kachel gedrückt oder passe das Dashboard in den Einstellungen an.

In Home Assistant: Lege diese Labels unter **Einstellungen > Bereiche, Labels & Zonen** an und weise sie zu.

| Label | Zuweisen an | Wirkung |
|---|---|---|
| `tv_hide` | Entität, Gerät oder Bereich | Erscheint nicht am Fernseher |
| `tv_favorite` | Entität | Erscheint als Favorit auf der Startseite |
| `no_security` | Entität | Zählt nicht zum Bereich Sicherheit |

Die ID des Labels muss genau stimmen. Home Assistant bildet sie aus dem Namen, nenne das Label also einfach `tv_hide`.

## Beispiele

Ersetze Platzhalter wie `media_player.your_apple_tv` durch deine eigenen Entitäten.

### Always-On-Mode vom iPhone oder iPad starten

![Always-On-Mode der Demo](images/sleep.jpg)

Du brauchst die [Apple-TV-Integration](https://www.home-assistant.io/integrations/apple_tv/) in Home Assistant.

1. Lege das Skript aus [examples/sleep-mode-script.yaml](examples/sleep-mode-script.yaml) an.
2. Füge in der App Kurzbefehle eine Home-Assistant-Aktion hinzu, die ein Skript ausführt, und wähle **Always-On Mode**.

Das Skript öffnet Assistant TV auch dann, wenn die App geschlossen ist. Es unterbricht, was gerade läuft.

### Always-On-Mode am Abend starten

[examples/sleep-mode-automation.yaml](examples/sleep-mode-automation.yaml) startet den Always-On-Mode um 22 Uhr, aber nur, wenn der Apple TV an ist und nichts abspielt.

### Kamerabild, wenn es klingelt

Im Always-On-Mode kann die Kamera erscheinen, wenn es klingelt.

1. Öffne in der App **Einstellungen > Always-On-Mode > Klingel und Bewegung**.
2. Wähle eine Kamera für deine Klingel und danach **Einblendung testen**.

Die App erkennt Klingeln an der Geräteklasse `doorbell` einer Ereignis-Entität. Ist deine Klingel nur ein Taster oder Kontakt, machst du sie mit [examples/doorbell.yaml](examples/doorbell.yaml) zur Klingel.

Einblendungen erscheinen nur, während der Always-On-Mode läuft, nicht über anderen Apps.

### Müllabfuhr

Installiere [Waste Collection Schedule](https://github.com/mampfes/hacs_waste_collection_schedule) und lege einen Sensor je Tonne an. Die App findet diese Sensoren von selbst und zeigt die nächste Abholung.

## Gut zu wissen

- **Live-Bild:** Die Kamera muss in Home Assistant als HLS-Stream verfügbar sein. Kameras, die nur WebRTC anbieten, zeigen kein Live-Bild.
- **Aufnahmen:** derzeit von Reolink-Kameras.
- **Vorschau auf dem Home-Bildschirm:** Lege die App in die oberste Reihe des Apple TV.
- **Zugriff von unterwegs:** Außerhalb des Heimnetzes brauchst du eine HTTPS-Adresse.

## Hilfe bei Problemen

| Problem | Das hilft |
|---|---|
| Home Assistant wird nicht gefunden | Erlaube der App in den Einstellungen des Apple TV den Zugriff auf das lokale Netzwerk oder gib die Adresse selbst ein, zum Beispiel `http://homeassistant.local:8123` |
| Die QR-Anmeldung wird nicht fertig | Verbinde das Handy mit demselben Netz wie den Apple TV, nicht mit einem Gastnetz |
| Ein Raum oder Gerät fehlt | Prüfe, ob die Entität in Home Assistant sichtbar ist, einem Bereich zugeordnet ist und kein Label `tv_hide` hat |
| Eine Akku-Kamera braucht lange | Sie muss erst aufwachen. Wähle bei der Klingel **Schnappschuss** statt Live-Bild |

## Fragen und Fehler melden

Erstelle ein [Issue](https://github.com/lucensius/assistant-tv/issues), gern auf Deutsch. Issues sind öffentlich: Poste dort **nie Token, Passwörter, die Adresse deines Home Assistant oder Kamerabilder**.

## Datenschutz

Die App verbindet sich direkt mit deinem eigenen Home Assistant. Es gibt keine Werbung, kein Tracking und keinen Server dazwischen.

---

Assistant TV ist eine unabhängige App und kein offizielles Produkt von Home Assistant.
