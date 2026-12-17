---
title: Troubleshooting Guide
description: Diagnose and resolve common aa-proxy connection issues.
---

# Troubleshooting Guide

This guide helps you diagnose and resolve common issues with **aa-proxy** connectivity and performance.

---

## 🧭 How It Works (Ideal Scenario)

Before troubleshooting connection problems, it’s important to understand how things should work in a perfect setup.

In an ideal situation:

1. Power up your device running **aa-proxy** and connect it to the car’s head unit (HU).  
   A freshly flashed image should boot up and wait for the first phone connection.

2. You should see a visible Wi‑Fi network named **aa-proxy** and a Bluetooth device named **aa-proxy-\***.  
   If neither is visible, there may be a **power issue** — check [Power Problems](#-power-and-usb-cable-problems).

3. Before the first connection, it’s a good idea to pair your **phone directly with the car (HU)** via Bluetooth — this ensures your phone has the correct hands-free profile.

4. On your phone, enable Bluetooth, search for new devices, and pair with **aa-proxy**.

5. Once paired, **Android Auto (AA)** will begin the initial connection process.

6. The phone receives Wi‑Fi credentials and connects to the **aa-proxy** Wi‑Fi network.

7. Under the hood, **aa-proxy** simultaneously connects to the car’s HU via Bluetooth, emulating a mobile device.

8. The phone should then automatically connect its Bluetooth audio profile to the HU.

9. After a successful connection, data packets flow in both directions — typically in **passthrough mode** (no modification).

10. The proxy saves the paired Bluetooth device in its configuration. On the next boot, **aa-proxy** automatically attempts to reconnect to that phone.

---

## ⚡ Power and USB Cable Problems

A poor-quality cable or incorrect port usage can cause unstable operation.

### 1. Cable Quality
- Use a **good-quality USB cable** — not all cables are equal.
- Better cables use thicker copper conductors and handle higher current.
- Price isn’t always a reliable indicator — some cheap cables perform better than expensive ones.

### 2. Correct USB Port

Ensure the device is powered from the correct **OTG/data port**.

#### Raspberry Pi Zero 2 W
![Raspberry Pi Zero 2 W ports](./images/rpi-zero2w-ports.png)

#### Radxa Zero 3W
![Radxa Zero 3W ports](./images/radxa-zero3w-ports.jpg)

### 3. LED Indicators (Radxa Only)

You can determine the device status by the **LED indicator**:

- **Steady green** → The device has power but cannot boot (check SD or eMMC image integrity).  
- **Double green blink (repeating)** → System booted and ready.

---

## 💽 SD Card Issues

It might sound odd, but **many strange behaviors** — freezes, partial boots, or random hangs — often trace back to a **faulty SD card**.

Try using a **different SD card** to eliminate this variable.

Based on user feedback, I've also seen quite a few issues related to flashing SD cards on Windows. Some common things worth checking:

- Avoid connecting the SD card reader through a USB hub. Connect it directly to your computer instead.
- If you're using **balenaEtcher**, try **Rufus**, or vice versa.
- Don't assume that a successful flashing process (with no reported errors) guarantees a properly written image. Sometimes simply flashing the image again, or using a different SD card, resolves the issue.

In some cases, the flashing process completes without any errors, yet the resulting SD card turns out to be unusable. Reflashing the same card or using a different one can make all the difference.

And last but not least — I know this might sound almost ridiculously obvious, but trust me, it has happened even to experienced users: **double-check the SD card orientation and make sure it's fully inserted into the slot.** Sometimes simply flipping the card around is all it takes to get everything working. Yes, I've actually received reports of this being the culprit! 😅

---

## 🔐 Connecting via SSH

If you need to access the device shell for diagnostics, you can connect via SSH once the system is up and on the same network.

---

## 🪵 Enabling Persistent Logging

By default, logs are only stored in memory for the current session (from boot to shutdown).  
If issues occur while driving and you cannot access logs immediately, enable **persistent logging** to the SD card:

```ini
logfile = /data/aa-proxy-rs.log
```

This appends logs across sessions.

> **Note:** Raspberry Pi devices have no **RTC clock**, so timestamps start from zero.  
> However, logs are still valuable for diagnosing what went wrong.

---

## 📶 Bluetooth Connection Problems

By default, **aa-proxy** automatically connects to known devices stored in its configuration.  
However, on some hardware (especially Raspberry Pi), the Bluetooth chipset can be unreliable.

If automatic reconnection causes issues, disable it by editing the config:

```ini
connect =
```

This forces manual pairing (as during the first setup) — useful for verifying that Bluetooth works properly and isolating issues.

---

## 🚗 Android Auto Keeps Loading: Pair the Phone With the Car's Bluetooth {#pair-with-car-bluetooth}

Some head units also need the phone to be paired with the car's own Bluetooth (hands-free), not only
with aa-proxy. Without it, the connection starts (in the log the TLS handshake and `AUTH_COMPLETE`
succeed, the phone sends some data), but then the phone goes almost idle, the car stays on "loading"
and the phone shows *Can't communicate with &lt;car's Bluetooth MAC&gt;*.

Pair the phone with the car from the car's phone setup menu. The phone then stays paired with both the
car and aa-proxy. Seen on a 2019 Honda CR-V, see [Head unit notes](/head-units#honda-cr-v-2019).

---

## 🔄 Resetting the Phone’s Android Auto Connection State

Sometimes Android Auto gets into a stuck state. To fully reset it:

1. Turn off Wi‑Fi  
2. Turn off Bluetooth  
3. Clear all Android Auto notifications (e.g., “Connecting to Android Auto...”)  
4. Turn Bluetooth back on

This often helps, especially after repeated failed connection attempts.

---

## 🧹 Forgetting Profiles

If nothing else works, perform a full profile reset:

- Forget **aa-proxy** Bluetooth profile on the phone  
- In Android Auto settings → forget your **car profile**  
- Forget the **car (HU)** Bluetooth profile on the phone  
- Forget the **phone** profile in the car (HU)  
- Factory reset **aa-proxy** (using WebUI/companion app) or manually:
  ```bash
  rm -rf /var/lib/bluetooth && sync && reboot
  ```

If the above procedure doesn't help, consider trying this [more extensive recovery procedure](https://github.com/aa-proxy/aa-proxy-rs/issues/72#issuecomment-3432468986). I've received feedback that it helped resolve issues that persisted after following the steps above.

---

## 🎵 Stuttering / Audio Dropouts

Some users experience **stuttering audio or lag**.  
The cause can vary — hardware limits, interference, or phone performance.

### Common causes and fixes:
- **Overheating:** Attach a small heatsink or use a ventilated case.  
- **Interference:** If issues occur in specific locations, change your Wi‑Fi channel.  
- **Poor mobile data:** If music buffers but navigation is smooth, network quality is likely the issue.  
- **Software updates:** Occasionally, Android Auto updates introduce regressions — see [Android Authority article](https://www.androidauthority.com/android-auto-stuttering-music-3597082/).

There’s no single solution — experiment with hardware, Wi‑Fi settings, and phone choice to minimize stuttering.

---

## 🔒 Connection Fails in MITM Mode (Older Head Units) {#connection-fails-in-mitm-mode}

In MITM mode (`mitm = true`) aa-proxy-rs terminates the encrypted (TLS) connection to the head unit
itself. By default it uses the **rustls** TLS library, which only implements modern cipher suites.
Some older head units only offer older ones (e.g. `TLS_RSA_WITH_AES_128_CBC_SHA`), so the TLS
handshake with them fails: the phone and the device connect, but Android Auto never starts on the car
screen, or it keeps retrying. The same head unit may work fine with MITM mode off.

If you have connection problems only with MITM mode on, try the **OpenSSL** backend, which still
supports these older ciphers. Set it in the web interface or in `/etc/aa-proxy-rs/config.toml`:

```toml
tls_backend = "openssl"
```

and restart aa-proxy-rs (or reboot the device).

For example, a 2020 Hyundai Kona on an AAWireless 1 (CS317) connected but never started Android Auto
with releases 1.2 and 1.3 until the OpenSSL backend was enabled, see
[aa-proxy-rs#144](https://github.com/aa-proxy/aa-proxy-rs/issues/144).

::: info
The OpenSSL backend is included in the release images. In a binary built without the
`openssl-backend` cargo feature, `tls_backend = "openssl"` falls back to rustls with a warning in the
log.
:::

---
