<img src="images/icon.png" width="160" alt="Symbol von Assistant TV">

# Assistant TV: Home-Assistant-App für Apple TV

**Eine native tvOS-App, die dein Home-Assistant-Dashboard auf den Apple TV bringt, gemacht für die Siri Remote.** Das ist die Supportseite mit Hilfe und kleinen Beispielen. [English version](README.md)

### [Beta über TestFlight laden](https://testflight.apple.com/join/jkFEnT6N)

![Always-On-Mode auf dem Apple TV: Querschnitt des Hauses, Räume leuchten, wenn dort Licht brennt](images/de/house.jpg)

## Funktionen

- **Automatisches Dashboard:** aufgebaut aus deinen Etagen, Bereichen und Geräten in Home Assistant
- **Smart Home steuern:** Licht, Klima, Rollos, Szenen, Sicherheit, Mediaplayer und To-do-Listen
- **Kameras:** Live-Bild am Fernseher und letzte Clips auf dem Home-Bildschirm des Apple TV
- **Always-On-Mode:** Uhr, Wetter und der Zustand deines Zuhauses, wenn der Fernseher nicht gebraucht wird, mit Kamerabild beim Klingeln
- **Anmeldung per QR-Code:** kein Token abtippen
- **Privat:** direkte Verbindung zu deinem eigenen Home Assistant, ohne Server dazwischen
- **Sprachen:** Deutsch, Englisch und Spanisch

## Screenshots

Bilder aus der eingebauten Demo.

<p>
<a href="images/de/home.jpg"><img src="images/de/home.jpg" width="49%" alt="Home-Assistant-Dashboard auf dem Apple TV mit Favoriten und Szenen"></a>
<a href="images/de/cameras.jpg"><img src="images/de/cameras.jpg" width="49%" alt="Home-Assistant-Kameras auf dem Apple TV mit Live-Bild und Aufnahmen"></a>
<a href="images/de/climate.jpg"><img src="images/de/climate.jpg" width="49%" alt="Klima und Thermostate aller Räume auf dem Apple TV"></a>
<a href="images/de/departure-board.jpg"><img src="images/de/departure-board.jpg" width="49%" alt="Abfahrtstafel mit Terminen, To-dos und Müllabfuhr"></a>
<a href="images/de/day-ring.jpg"><img src="images/de/day-ring.jpg" width="49%" alt="Der Tag als Ring mit Tageslicht und Terminen"></a>
<a href="images/de/custom-view.jpg"><img src="images/de/custom-view.jpg" width="49%" alt="Eigene Ansicht mit Uhr, Wetter, Kalender, Sensoren und Musik"></a>
</p>

## Beta installieren

Du brauchst einen Apple TV mit tvOS 18 oder neuer.

1. Öffne den [TestFlight-Link](https://testflight.apple.com/join/jkFEnT6N) auf dem iPhone oder iPad und nimm die Einladung an.
2. Installiere **TestFlight** aus dem App Store auf dem Apple TV. Verwende denselben Apple Account.
3. Öffne TestFlight auf dem Apple TV und installiere **Assistant TV**.

> Der Quellcode der App ist nicht Teil dieses Repositorys.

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

![Always-On-Mode mit Daten aus Home Assistant auf dem Apple TV](images/sleep.jpg)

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

Erstelle ein [Issue](https://github.com/lucensius/assistant-tv/issues), gern auf Deutsch, oder schick Feedback über TestFlight. Issues sind öffentlich: Poste dort **nie Token, Passwörter, die Adresse deines Home Assistant oder Kamerabilder**.

## Datenschutz

Die App verbindet sich direkt mit deinem eigenen Home Assistant. Es gibt keine Werbung, kein Tracking und keinen Server dazwischen.

---

Assistant TV ist eine unabhängige App und kein offizielles Produkt von Home Assistant.
