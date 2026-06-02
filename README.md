# HPLIP Releases Mirror

This repository hosts a mirror of the [**HP Linux Imaging and Printing (HPLIP)**](https://developers.hp.com/hp-linux-imaging-and-printing) releases. HPLIP is the official open‑source driver suite for HP printers, scanners, and all‑in‑one devices on Linux systems. It supports printing, scanning, and faxing for **over 3,490 HP devices** and is included by default in most major Linux distributions.

## 📥 For Users – Downloading HPLIP from This Mirror

If you need the **latest HPLIP version** or a specific older release, you can fetch it directly from this mirror.

### Download and install the latest release

```bash
VERSION=$(curl -s https://api.github.com/repos/arembez/hplip/releases/latest | grep -o '"tag_name": "[^"]*"' | cut -d '"' -f4)
curl -L "https://api.github.com/repos/arembez/hplip/tarball/refs/tags/$VERSION" | tar -xz && \
cd $(ls -d arembez-hplip-*/ | head -1) && \
chmod +x *.run && \
./$(ls *.run | head -1)
```

### Or specified version

```bash
VERSION="v3.25.8"
curl -L "https://api.github.com/repos/arembez/hplip/tarball/refs/tags/$VERSION" | tar -xz && \
cd $(ls -d arembez-hplip-*/ | head -1) && \
chmod +x *.run && \
./$(ls *.run | head -1)
```

## 📄 License and Legal Information

HPLIP is **free and open‑source software**, distributed under a combination of licenses:

- **GNU General Public License (GPL) v2** and **v3**
- **MIT license**
- **BSD license**

Each source file indicates which license applies to that file.

> **Note on binary plug‑ins**: A small number of HP devices require proprietary binary plug‑ins to enable full functionality. These plug‑ins are **not** open source and are distributed under a separate end‑user license agreement. They are not included in this mirror of the open‑source releases.

## 🤝 Contributing & Support

- **Report issues**: If you find a problem with a mirrored file (e.g., corrupt download, missing version), please open an issue in this repository.
- **General HPLIP support**: Visit the [HP Developers Portal](https://developers.hp.com/hp-linux-imaging-and-printing/support) or search the [knowledge base](https://developers.hp.com/search/site).
- **Mirror maintenance requests**: For questions about becoming an official HPLIP mirror, contact the HP HPLIP team via the [Get Help](https://developers.hp.com/hp-linux-imaging-and-printing/support) page.

## 📚 Additional Resources

- [Official HPLIP Home Page](https://developers.hp.com/hp-linux-imaging-and-printing)
- [Release Notes](https://developers.hp.com/hp-linux-imaging-and-printing/release_notes)
- [List of Supported Printers](https://developers.hp.com/hp-linux-imaging-and-printing/supported_devices/index)
- [SourceForge Project Page](https://sourceforge.net/projects/hplip/)
- [GitHub repository (upstream tarballs tracked in git)](https://github.com/zdohnal/hplip)

---
