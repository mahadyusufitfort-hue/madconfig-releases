# Madconfig: network scanner for Windows

**Find, map and audit every device on an office network in about a minute.** Made for IT technicians, MSPs, network admins and CCTV installers.

[**Website**](https://getmadtools.com/madconfig/?s=github) · [**Download for Windows**](https://getmadtools.com/download.php?s=github) · [**Microsoft Store**](https://apps.microsoft.com/detail/9NV7M3VHPSMW) · [Guides](https://getmadtools.com/guides/?s=github)

Free download · every feature unlocked for 5 days · Windows 10 / 11 · no account · works offline

![Madconfig overview: hosts, cameras, firewalls and the network radar](https://getmadtools.com/images/overview.jpg)

## What it does

| | |
|---|---|
| **Device discovery** | Every host on the subnet with IP, MAC, vendor and hostname. ICMP, ARP, mDNS, NetBIOS and TCP probes run together, so devices that ignore ping still show up. |
| **Device types** | Sorted into Firewall, Router, Camera, Computer, NAS, Printer, Phone, TV and IoT. Recognises 40+ firewall, router and camera brands (FortiGate, SonicWall, pfSense, Sophos, UniFi, MikroTik, Hikvision, Dahua, Reolink, Axis…). |
| **Cameras & NVRs** | Finds IP cameras and recorders by MAC vendor and by RTSP / DVR ports (554, 8000, 37777, 34567). |
| **Topology map** | Internet, gateway and every device on one live radial map, coloured by type. |
| **Security audit** | A score out of 100, with findings such as open Telnet, FTP, VNC, RDP or database ports, ARP spoofing, rogue DHCP and weak Wi-Fi. |
| **Sites & password vault** | Each office is recognised by its gateway, and device logins are saved by **MAC address** (not IP), encrypted with Windows DPAPI. Every client's 192.168.1.1 gets the right password. One-click auto-login to web panels. |
| **Monitor & alerts** | Re-scans every few minutes and shows a Windows notification when a device joins or goes offline. |
| **Reports** | PDF or HTML report with the topology map, or an Excel workbook with a sheet per device category. |
| **Network tools** | Ping, continuous ping, traceroute, PathPing, DNS lookup, port scan and Wake-on-LAN. |

![Madconfig topology map of an office network](https://getmadtools.com/images/topology.jpg)

## Download

- **[Installer (latest release)](https://getmadtools.com/download.php?s=github)**, or pick a version under [Releases](https://github.com/mahadyusufitfort-hue/madconfig-releases/releases).
- **[Microsoft Store](https://apps.microsoft.com/detail/9NV7M3VHPSMW)** installs with no SmartScreen warning and updates through the Store.

After installing, right-click Madconfig → **Run as administrator** for a complete ARP table.

## Trial & licence

Every feature works for 5 days. After that, send the Machine ID shown in *Settings → Licence* to **hello@getmadtools.com** and you get a key for that PC. Activation is offline. [How licences work →](https://getmadtools.com/madconfig/?s=github#licence)

## Privacy

Scans, sites and saved passwords stay on your PC. Madconfig only goes online for the public-IP lookup on the overview, the update check and its interface fonts. See the [privacy policy](https://getmadtools.com/privacy.html).

## Guides & comparisons

- [How to find all devices on your network in Windows](https://getmadtools.com/guides/find-all-devices-on-network/?s=github)
- [How to find every IP camera and NVR on your network](https://getmadtools.com/guides/find-ip-cameras-on-network/?s=github)
- [How to find an IP address from a MAC address (and MAC from IP)](https://getmadtools.com/guides/find-ip-from-mac-address/)
- [How to find the IP address of a device on your network](https://getmadtools.com/guides/find-device-ip-address/)
- [How to find your router's IP address on Windows](https://getmadtools.com/guides/find-router-ip-address/)
- [What is ONVIF, and how to find ONVIF cameras](https://getmadtools.com/guides/onvif-camera-discovery/)
- [Advanced IP Scanner alternative for Windows](https://getmadtools.com/madconfig/advanced-ip-scanner-alternative/?s=github)
- [Angry IP Scanner alternative for Windows](https://getmadtools.com/madconfig/angry-ip-scanner-alternative/?s=github)

## More from MadTools

**[MadPDF](https://getmadtools.com/madpdf/?s=github)**: an offline PDF editor for Windows that edits, signs, converts and OCRs PDFs in **English and Arabic**.

---

Use Madconfig only on networks you own or are authorised to manage. · [getmadtools.com](https://getmadtools.com/?s=github)

*This repository hosts Madconfig's release builds and update files; the app's source code is not published here.*
