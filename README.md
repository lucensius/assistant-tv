<img src="images/icon.png" width="160" alt="Assistant TV icon">

# Assistant TV

**Your Home Assistant on Apple TV.** This is the support page with help and small examples. [Deutsche Version](README.de.md)

![Home page of the demo](images/home.jpg)

> The app is not available in the App Store yet. The source code is not part of this repository.

## Getting started

1. Open Assistant TV. It looks for Home Assistant in your home network.
2. Scan the QR code with your phone and log in on your own Home Assistant page. Your phone must be on the same network as the Apple TV.
3. Done. The app builds the dashboard from your floors, areas and devices.

No Home Assistant at hand? Choose **View demo** on the login screen.

**Tip:** Assign your devices to areas and your areas to floors in Home Assistant. That is all the app needs for a tidy dashboard.

## Choose what is shown

On the TV: hold the select button on a tile, or open the settings and customize the dashboard.

In Home Assistant: create these labels under **Settings > Areas, labels & zones** and assign them.

| Label | Assign to | Effect |
|---|---|---|
| `tv_hide` | entity, device or area | Not shown on the TV |
| `tv_favorite` | entity | Shown as a favorite on the home page |
| `no_security` | entity | Not counted in the security section |

The label's ID must match exactly. Home Assistant creates it from the name, so simply name the label `tv_hide`.

## Examples

Replace `media_player.your_apple_tv` and similar placeholders with your own entities.

### Start Always-On Mode from iPhone or iPad

![Always-On Mode of the demo](images/sleep.jpg)

You need the [Apple TV integration](https://www.home-assistant.io/integrations/apple_tv/) in Home Assistant.

1. Create the script from [examples/sleep-mode-script.yaml](examples/sleep-mode-script.yaml).
2. In the Shortcuts app, add a Home Assistant action that runs a script and choose **Always-On Mode**.

The script opens Assistant TV even if it is closed. It interrupts whatever is playing.

### Start Always-On Mode in the evening

[examples/sleep-mode-automation.yaml](examples/sleep-mode-automation.yaml) starts Always-On Mode at 10 pm, but only if the Apple TV is on and nothing is playing.

### Camera when the doorbell rings

During Always-On Mode, the camera can appear when someone rings.

1. In the app, open **Settings > Always-On Mode > Doorbell and motion**.
2. Choose a camera for your doorbell, then **Test the pop-up**.

The app finds doorbells by the device class `doorbell` of an event entity. If yours is just a button or a contact, turn it into a doorbell with [examples/doorbell.yaml](examples/doorbell.yaml).

Pop-ups appear only while Always-On Mode is running, not on top of other apps.

### Waste collection

Install [Waste Collection Schedule](https://github.com/mampfes/hacs_waste_collection_schedule) and create one sensor per bin. The app finds these sensors on its own and shows the next pickup.

## Good to know

- **Live view:** The camera must be available in Home Assistant as an HLS stream. Cameras that only offer WebRTC do not show a live picture.
- **Recordings:** Currently from Reolink cameras.
- **Home Screen preview:** Move the app to the top row of the Apple TV Home Screen.
- **Remote access:** Outside your home network you need an HTTPS address.

## Troubleshooting

| Problem | What helps |
|---|---|
| Home Assistant is not found | Allow local network access for the app in the Apple TV settings, or enter the address yourself, for example `http://homeassistant.local:8123` |
| QR login does not finish | Connect the phone to the same network as the Apple TV, not to a guest network |
| A room or device is missing | Check that the entity is visible in Home Assistant, assigned to an area and has no `tv_hide` label |
| A battery camera takes long to appear | It has to wake up first. For the doorbell, choose **Snapshot** instead of the live view |

## Ask a question or report a problem

Open an [issue](https://github.com/lucensius/assistant-tv/issues). Issues are public, so please **never post tokens, passwords, your Home Assistant address or camera images**.

## Privacy

The app connects directly to your own Home Assistant. There are no ads, no tracking and no server in between.

---

Assistant TV is an independent app and not an official Home Assistant product.
