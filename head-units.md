---
title: Head Unit Notes
description: Settings that specific cars and head units need to work with aa-proxy.
---

# Head Unit Notes

Most head units work with the default settings. Some need a few options changed. This page collects
what users found for specific cars. If your car needs something that is not listed here, please
describe it in an [issue](https://github.com/aa-proxy/aa-proxy-rs/issues) together with the relevant
part of the log, so it can be added.

All options below can be set in the web interface (most of them are *advanced* options) or in
`/etc/aa-proxy-rs/config.toml`. The USB options apply after a restart of aa-proxy-rs (or a reboot).

Typical signs in the log that the head unit needs one of the settings below:

| Log / behavior | See |
|---|---|
| `MTP stage failed` / `did not enable the accessory gadget`, a prompt on the car screen | [Head units that ask the driver first](#ask-the-driver-first) |
| `MTP stage failed` / `did not enable the accessory gadget`, Android Auto starts only after tapping its icon | [Presenting the phone's USB identity](#usb-identity) |
| `unexpected transfer stall` right after `Using FunctionFS accessory session` | [Presenting the phone's USB identity](#usb-identity) |
| The connection works only with MITM mode off | [Connection fails in MITM mode](/troubleshooting#connection-fails-in-mitm-mode) |
| The car keeps "loading", the phone shows *Can't communicate with &lt;car's Bluetooth MAC&gt;* | [Pair the phone with the car's Bluetooth](/troubleshooting#pair-with-car-bluetooth) |

The `🔌 car AOA string` lines in the log show what the car sent during the USB handshake (AOA). If
they are missing, the car did not start the Android Auto handshake at all.

---

## Head units that ask the driver first {#ask-the-driver-first}

Some head units, like the Ford SYNC 3, show a prompt such as "Enable Android Auto?" when the USB
device is connected and start Android Auto only after the driver answers it. With the default settings
aa-proxy-rs gives up waiting after a few seconds, while the prompt is still on the screen, and the
connection never comes up. The log then shows the `MTP stage failed` / `did not enable the accessory
gadget` warnings, and the `🔌 car AOA string` lines show what the car sent so far.

For such a head unit, enable `legacy` mode and raise the USB waits:

```toml
legacy = true
usb_gadget_accessory_start_wait_secs = 90  # time to answer the prompt (default 6)
usb_gadget_enable_wait_secs = 30           # default 5
```

Only use longer waits when your head unit needs them: they also make aa-proxy-rs wait that long before
it retries when something goes wrong on the USB side.

---

## Presenting the phone's USB identity {#usb-identity}

aa-proxy-rs presents its own USB identity to the car: the name `aa-proxy`, the board's serial number
and the ids `18d1:4ee1`. Some head units treat such a device differently than your phone on a cable:
they do not start Android Auto by themselves, or they do not start the Android Auto (AOA) handshake at
all. aa-proxy-rs can present your phone's USB identity instead:

```toml
legacy = true
usb_gadget_serial = "<your phone's USB serial>"
usb_gadget_manufacturer = "Google"
usb_gadget_product = "<your phone's model, as it reports it on USB>"
usb_gadget_mtp_vendor_id = "18d1"   # legacy mode only
usb_gadget_mtp_product_id = "4ee7"  # legacy mode only
```

Take the values from your phone connected to a computer the same way as to the car (e.g. with or
without USB debugging): `adb devices` shows the serial, `lsusb -v` the ids (`idVendor`, `idProduct`)
and the strings (`iManufacturer`, `iProduct`, `iSerial`). The ids above are a Pixel with USB debugging
on; without it, a Pixel uses `4ee1`.

Empty options keep the default identity (`aa-proxy`, the board's serial, `18d1:4ee1`). The vendor and
product id only change the MTP stage of `legacy` mode; the accessory stage always uses the standard
Android Auto ids. The options apply after a restart of aa-proxy-rs.

Which of the values a car checks differs between head units. The Honda CR-V 2019 only checks the
MTP-stage ids (see [Honda CR-V 2019](#honda-cr-v-2019)); for other cars it is not known yet, so start
with all of them. If you find out for your car, please report it.

---

## Ford SYNC 3 {#ford-sync-3}

### "Enable Android Auto?" prompt

SYNC 3 asks the driver before it starts Android Auto. Use `legacy = true` and the longer USB waits
described in [Head units that ask the driver first](#ask-the-driver-first).

### Incoming calls: the caller hears nothing {#ford-sync-3-calls}

Some head units lose the microphone on incoming calls when the phone plays its ringtone over the car
("in-band ringing"): you can answer and hear the caller, but the caller hears nothing, while outgoing
calls work. This is seen on Ford SYNC 3 set to its own ringtone. The car's "Use Phone Ringtone" setting
avoids it but is reset at every drive, and recent Android versions no longer have the developer option
that turned in-band ringing off.

Android turns in-band ringing off while more than one hands-free device is connected. With

```toml
bt_hfp_guard = true
```

aa-proxy-rs stays connected to the phone during the Android Auto session as a second, silent
hands-free device. It tells the phone (Android 14+) that it must never take calls, never be the active
device and never get in-band ringing, so calls stay on the car and the phone stops ringing in-band.
The log shows `connected as a silent second hands-free unit` when it works; a phone that refuses this
(older Android) is left alone. The phone lists aa-proxy-rs as a connected device during the session.
It is not used together with `bt_sco` (which routes the calls through aa-proxy-rs) or `bt_poweroff`.

---

## Android Automotive: Volvo, Polestar and other cars with "Google built-in" {#android-automotive}

Head units based on Android Automotive remember the "start Android Auto" choice per USB device,
identified by its serial number, vendor id and product id. They start Android Auto by itself for your
phone on a cable, but not for aa-proxy-rs, which presents its own identity: the car shows its home
screen until you tap the Android Auto icon, and the log shows `MTP stage failed` / `did not enable the
accessory gadget` until then.

Present your phone's USB identity, see [Presenting the phone's USB identity](#usb-identity).

Reported to work on a 2024 Volvo S60 with a Pixel.

---

## Honda CR-V 2019 (Display Audio) {#honda-cr-v-2019}

Reported on a Raspberry Pi 4 with a Pixel 9 Pro in
[aa-proxy-rs#161](https://github.com/aa-proxy/aa-proxy-rs/issues/161). Wireless Android Auto works
after two changes:

1. **Present a Pixel's USB ids in the MTP stage** (`legacy = true` with
   `usb_gadget_mtp_vendor_id = "18d1"` and `usb_gadget_mtp_product_id = "4ee7"`, see
   [Presenting the phone's USB identity](#usb-identity)). The car decides on these ids only: with the
   default `18d1:4ee1` it enumerates the device but never starts the Android Auto handshake (no
   `🔌 car AOA string` lines); the log shows `MTP stage failed` and, after the fallback to the
   accessory gadget, `No USB accessory session available` or `unexpected transfer stall`. The serial
   number alone does not help, and the manufacturer, product and serial can stay at their defaults.
   With `18d1:4ee7`, the car starts the handshake within a second. This is not an Android Automotive
   head unit, so other head units may check the ids too.
2. **Pair the phone with the car's own Bluetooth** as well (from the car's phone setup menu), see
   [Pair the phone with the car's Bluetooth](/troubleshooting#pair-with-car-bluetooth). The phone
   stays paired with both the car and aa-proxy.

The default USB waits are enough. The `usb_gadget_mtp_*` options need a version newer than 1.3.0.

```toml
legacy = true
usb_gadget_mtp_vendor_id = "18d1"
usb_gadget_mtp_product_id = "4ee7"  # Pixel with USB debugging on
```

While connecting, the head unit shows "Connected device is not responding", "No connected devices",
"Connected device is not responding" again and then "loading" before Android Auto comes up. This is
normal: the first messages appear while aa-proxy-rs starts and connects the phone over Bluetooth and
Wi-Fi, the second "not responding" during the switch from the MTP stage to Android Auto.

---

## Hyundai Kona 2020 {#hyundai-kona-2020}

With MITM mode on, the head unit only supports older TLS ciphers: Android Auto never starts until the
OpenSSL backend is enabled (`tls_backend = "openssl"`). Reported on an AAWireless 1 (CS317) in
[aa-proxy-rs#144](https://github.com/aa-proxy/aa-proxy-rs/issues/144), see
[Connection fails in MITM mode](/troubleshooting#connection-fails-in-mitm-mode).
