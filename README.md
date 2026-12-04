<div align="center">

```
  ██████╗ █████╗ ██████╗ ██████╗  ██████╗ ███╗   ██╗
 ██╔════╝██╔══██╗██╔══██╗██╔══██╗██╔═══██╗████╗  ██║
 ██║     ███████║██████╔╝██████╔╝██║   ██║██╔██╗ ██║
 ██║     ██╔══██║██╔══██╗██╔══██╗██║   ██║██║╚██╗██║
 ╚██████╗██║  ██║██║  ██║██████╔╝╚██████╔╝██║ ╚████║
  ╚═════╝╚═╝  ╚═╝╚═╝  ╚═╝╚═════╝  ╚═════╝╚═╝  ╚═══╝
```

# Carbon Desktop Suite

**v1.0 — Alpha · Based on Debian Trixie (13) · amd64**

[![Release](https://img.shields.io/badge/release-1.0--alpha-blue?style=flat-square)](#)
[![Base](https://img.shields.io/badge/base-Debian%2013%20Trixie-red?style=flat-square)](#)
[![Arch](https://img.shields.io/badge/arch-amd64-green?style=flat-square)](#)
[![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)](#license)

*A curated, multi-flavour Linux desktop experience — installed your way.*

</div>

# BASE
Carbon Base Layer :
   1. LIGHTDM Login Manager sebagai default  ( lebih dingan dibandingkan dengan GDM3)
   2. LIGHTDM_greeter-settings  untuk pengaturan lightdm
   3.  Gnome-Minimal  (Debian Desktop Environment)
   4.  Carbon-Kernel ( Kernel berbasis Debian menggunakan Patch BORE seperti pada CachyOS meningkatkan kinerja dan Smooth Desktop)
   5.  Kernel Manager 
   6.  starship
   7 . pywal

# Gnome
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/gnome/1.png" />
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/gnome/2.png" />
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/gnome/3.png" />
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/gnome/4.png" />

# XFCE 
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/xfce/1.png" />
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/xfce/2.png" />

# OpenBox
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/openbox/1.png" />
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/openbox/2.png" />
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/openbox/3.png" />

# Niri
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/niri/0.png" />
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/niri/1.png" />
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/niri/2.png" />
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/niri/4.png" />
<img src="https://github.com/Kecubunk/Carbon-Debian/blob/master/niri/5.png" />


# HOW TO INSTALL 
1. INSTALL DEBIAN 13 menggunakan pilih hanya Debian Desktop Environment saja ( pasti akan menginstall Minimal GONME )
2. Download Carbon-Base sebagai base layer
3. Install menggunakan
   
```
sudo apt install /carbon-base*.deb

```
atau 
```
sudo dpkg -i carbon-base*.deb jika muncul error pergunakan sudo apt --fix-broken install

```
4. Lalu Download Desktop Environment yg dikehendaki setelah Carbon-Base selesai diinstall 
