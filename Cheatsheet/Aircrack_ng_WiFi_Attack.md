# Wi-Fi Security Audit Lab 📶 — Aircrack-ng Defensive Testing

This guide is for checking the wireless security of **your own router or an isolated training access point**.

> Do not scan, target, capture traffic from, disconnect clients from, or attempt to recover passwords for nearby networks that you do not own or have written permission to test.

## What This Safe Lab Covers

- Checking the wireless interface
- Installing Aircrack-ng
- Enabling monitor mode
- Viewing wireless networks passively
- Identifying your own access point
- Stopping monitor mode correctly
- Improving Wi-Fi password and router security

This guide intentionally does **not** include instructions for deauthentication, capturing another network’s authentication exchange, or cracking Wi-Fi passwords.

---

## Part 1 — Install Aircrack-ng

```bash
sudo apt update
sudo apt install aircrack-ng -y
```

Verify:

```bash
aircrack-ng --help
```

---

## Part 2 — Check the Wireless Interface

```bash
iwconfig
```

You can also use:

```bash
ip link
iw dev
```

A wireless interface may appear as:

```text
wlan0
```

If no wireless interface appears, check the USB adapter:

```bash
lsusb
```

VirtualBox normally requires a compatible USB Wi-Fi adapter attached directly to the Kali virtual machine.

---

## Part 3 — Check Monitor-Mode Support

```bash
iw list
```

Look for:

```text
Supported interface modes:
    * managed
    * monitor
```

If `monitor` is missing, the adapter or driver may not support monitor mode.

---

## Part 4 — Stop Conflicting Processes

Check conflicting services:

```bash
sudo airmon-ng check
```

For an isolated lab session:

```bash
sudo airmon-ng check kill
```

This normally disconnects Kali from Wi-Fi temporarily.

---

## Part 5 — Enable Monitor Mode

Assuming the interface is `wlan0`:

```bash
sudo airmon-ng start wlan0
```

The monitor interface is commonly renamed to:

```text
wlan0mon
```

Confirm it:

```bash
iwconfig
```

or:

```bash
iw dev
```

---

## Part 6 — Passively View Wireless Networks

```bash
sudo airodump-ng wlan0mon
```

The output may show:

- **BSSID** — access point MAC address
- **CH** — wireless channel
- **PWR** — approximate signal strength
- **ENC** — encryption type
- **ESSID** — network name

Press `Ctrl + C` to stop.

Only identify and document the access point that belongs to you or your training lab.

---

## Part 7 — Record Your Own Router Information

From your own router administration panel, note:

```text
SSID
BSSID
Channel
Security mode
Firmware version
```

Compare this with the passive scan so you correctly identify your own access point.

Do not select or target another person’s BSSID.

---

## Part 8 — Safe Security Checks

Recommended security:

```text
WPA3-Personal
```

or:

```text
WPA2-Personal with AES/CCMP
```

Avoid:

```text
Open Wi-Fi
WEP
WPA-TKIP
```

Also:

- Disable WPS
- Update router firmware
- Change default router-admin credentials
- Disable remote administration when not required
- Use a guest network for visitors and IoT devices
- Use a unique Wi-Fi passphrase of at least 16 characters, preferably 20 or more

---

## Part 9 — About Wordlists and Password Recovery

Aircrack-ng can compare captured authentication data with candidate passwords from a wordlist.

However:

- It only succeeds when the correct password exists in the candidate list.
- Strong, long, unique passphrases make wordlist recovery impractical.
- Testing a network without authorization is illegal and unethical.

For your own router, use safe recovery methods:

1. Check your password manager or router label.
2. View the saved password from an authorized connected device.
3. Log in to the router administration panel.
4. Change the Wi-Fi password.
5. Factory-reset the router only when you own it and understand that settings will be erased.

---

## Part 10 — Stop Monitor Mode

```bash
sudo airmon-ng stop wlan0mon
```

Restart networking:

```bash
sudo systemctl restart NetworkManager
sudo systemctl restart wpa_supplicant
```

Check the interface:

```bash
iwconfig
```

---

## Common Problems

### `iwconfig: command not found`

```bash
sudo apt install wireless-tools -y
```

### No wireless interface appears

```bash
ip link
lsusb
```

In VirtualBox:

```text
Devices → USB → Select the wireless adapter
```

### Internet stops working after `check kill`

```bash
sudo airmon-ng stop wlan0mon
sudo systemctl restart NetworkManager
sudo systemctl restart wpa_supplicant
```

### `Operation not permitted`

Use `sudo`:

```bash
sudo airmon-ng start wlan0
```

---

## Expected Result

The adapter enters monitor mode, passively displays wireless signals, and allows you to identify and review the configuration of your own access point. After the lab, monitor mode is stopped and normal networking is restored.

## Defensive Conclusion

Use WPA3 or WPA2-AES, disable WPS, install firmware updates, use a long unique passphrase, separate guest devices, and regularly review the router for unknown clients.
