# sysnet-info

A lightweight Windows utility built with Python that collects and displays system and network details in one place.

## What It Collects

- **Public IP** (external address)
- **Local IP** (local network interface address)
- **Computer Name** (host name)
- **Windows Version** (OS version/build details)
- **MAC Address** (network adapter hardware address)
- **Default Gateway** (local router/gateway address)
- **DNS Server** (configured Domain Name System resolver address)

## Installation

### Download Release Binary
1. Go to the **Releases** page on GitHub.
2. Download `info-lookup.exe` (or the latest versioned `.exe`).
3. Run it on Windows.

### Build from Source
```bash
git clone [https://github.com/randomtechguyfromusa/sysnet-info.git](https://github.com/randomtechguyfromusa/sysnet-info.git)
cd sysnet-info
pip install pyinstaller
pyinstaller --onefile --windowed --name info-lookup info-lookup.py
