# epson-inkjet-printer-m105

AUR package for the Epson M105 inkjet printer driver on Arch Linux.

The PKGBUILD downloads Epson's official `epson-inkjet-printer-201215w` 1.0.1
Debian package, unpacks it and installs the CUPS filter, the shared
libraries and the M105 PPD. According to the package description, the same
driver covers the M100 and M200 as well.

> **Note:** this AUR package was later merged into
> [`epson-inkjet-printer-201215w`](https://aur.archlinux.org/packages/epson-inkjet-printer-201215w).
> This repository keeps the original package and its history.

## Requirements

- x86_64
- `cups`, `ghostscript`, `cups-filters` (pulled in by `makepkg -s`)
- `base-devel`

## Install

```sh
git clone https://github.com/mighty-baseplate/epson-m105-aur.git
cd epson-m105-aur
makepkg -si
```

Then add the printer through CUPS (for example at http://localhost:631) and
pick the Epson M105 Series driver.

## License

The driver is Epson's and is under Epson's own license. The package installs
it at `/usr/share/licenses/epson-inkjet-printer-m105/COPYING.EPSON`.
