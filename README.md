# Wonder Note

ESPHome firmware that turns the Seeed reTerminal Sticky into a small kitchen
panel for Home Assistant: a shopping list you can tick off, two light
switches, timers, and push-to-talk voice. Everything runs against your own
Home Assistant. Nothing in the firmware calls an outside service.

It is a cut-down, hardened derivative of
[reterminal-sticky-voice-companion](https://github.com/sira-fiinikkusu/reterminal-sticky-voice-companion),
which is itself built on Seeed's official ESPHome hardware example.

## What it does

Four pages, changed with the up and down buttons:

| Page | Shows | Touch |
|---|---|---|
| Home | Day and date, next timer, open shopping items, light state, last voice exchange | Tap a light to toggle it |
| Shopping | Open items from one Home Assistant to-do list | Tap the circle to complete an item |
| Lights | Two lights or light groups | Tap a row to toggle; third row turns both off, or both on when both are off |
| Timers | Running timers, shown as the time they end | Quick-start buttons for 5, 10, 15, 30 and 60 minutes; Custom starts a voice request; tap a running timer to cancel it |

On battery the device sleeps after three minutes without a press or touch
and shows a sleep screen with the date. Touch cannot wake it: press any
button, and Home comes back. On external power it stays awake.

Voice: press OK, speak, then press OK again (or hold OK while speaking and
let go). The request goes to the Home Assistant Assist pipeline you choose
for the device. If you do nothing, it ends when Home Assistant hears
silence, which does not happen in a room with a television on. The reply is drawn as text. The Sticky
has a buzzer, not a speaker, so there is no spoken reply. There is no wake
word: the microphone streams only after a button press.

## What is different from upstream

- Home Assistant API encryption is on.
- The setup hotspot has no default password. It comes from `secrets.yaml`.
- Serial (Improv) provisioning is removed.
- The Wi-Fi and captive portal components log at WARN. At the default level
  ESPHome writes the hotspot password to the serial log at boot, and the home
  Wi-Fi password when the setup page is saved.
- No custom API actions are exposed.
- The notes, household board, agenda and weather pages are removed.
- The shopping list is fetched directly with `todo.get_items`, so no template
  bridge sensors are needed in Home Assistant.
- No fixed awake window: the device stays awake while it has no Wi-Fi (first
  30 minutes after boot) so the setup hotspot does not vanish mid-setup.

## Requirements

- Seeed reTerminal Sticky (ESP32-S3, 8 MB PSRAM, 32 MB flash)
- Home Assistant with the ESPHome integration
- An Assist pipeline with speech-to-text, if you want voice
- ESPHome 2026.11 or newer
- A 2.4 GHz Wi-Fi network

## Setup

1. Copy `secrets.example.yaml` to `secrets.yaml` and replace every value.
2. Copy `local.example.yaml` to `local.yaml` and set your entities: one to-do
   list and two lights. Both files are git-ignored.
3. In Home Assistant, create a toggle helper named `sticky_stay_awake`.
4. Build: `esphome compile local.yaml`.
5. Back up the stock firmware before the first flash if you may want it back:
   `esptool read-flash 0 0x2000000 stock.bin`. If the read fails with a
   serial error, lower the baud rate (230400 worked here; 460800 did not).
6. Flash `firmware.factory.bin` at offset `0x0` over USB.
7. The device raises a hotspot (default name `Wonder-Note-Setup`). Join it with
   the `ap_password` you set, open `192.168.4.1` if no page appears, type the
   network name and password, and save.
8. Add the device in Home Assistant with the API key. In the ESPHome device
   options, allow the device to perform Home Assistant actions. Choose its
   Assist pipeline.

The compiled firmware contains your secrets. Do not share or commit it.

## Network

Home Assistant needs to reach the device on TCP 6053 (API) and TCP 3232
(wireless updates). The device needs no internet access.

## Status

Confirmed on one device: display and page navigation, light toggles, the
shopping list display, Wi-Fi setup through the hotspot, and adoption in Home
Assistant with encryption.

Not yet confirmed: battery life and deep-sleep behaviour, timers, and
completing shopping items by touch.

Every repaint is a full e-paper refresh. Partial refresh is untested.

## Credits and licence

MIT. Built on the work of Seeed Studio and sira-fiinikkusu; see `LICENSE`.
The hardware bring-up, the microphone fix after deep sleep
(`usb_jtag_release.h`), the fuel gauge readings and the timer ledger are
theirs.
