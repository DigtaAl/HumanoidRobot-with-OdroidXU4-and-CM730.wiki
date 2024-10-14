# Instalasi Ubuntu di Odroid XU-4

## Persiapan
1. **Siapkan eMMC**
2. **Siapkan card reader**
3. **Siapkan converter eMMC to microSD**
4. **Download [balenaEtcher](https://www.balena.io/etcher/)**

## Download File Image Ubuntu Odroid-XU4
- **Ubuntu 18.04:**
  [Unduh file Ubuntu 18.04](https://odroid.in/ubuntu_18.04lts/XU3_XU4_MC1_HC1_HC2/ubuntu-18.04.3-4.14-mate-odroid-xu4-20190929.img.xz)  
  Pastikan file bernama `XU4` dengan ukuran lebih dari 1GB dan format akhir `.img.xz`  
  (Contoh: `ubuntu-18.04-4.14-mate-odroid-xu4-20180501.img.xz`)

- **Ubuntu 16.04:**
  [Unduh file Ubuntu 16.04](https://odroid.in/ubuntu_16.04lts/ubuntu-16.04-mate-odroid-xu3-20161011.img.xz)  
  Pastikan file memiliki ukuran lebih dari 1GB dan format akhir `.img.xz`  
  (Contoh: `ubuntu-16.04-4.14-mate-odroid-xu4-20180501.img.xz`)

## Proses Flashing eMMC
1. Install dan jalankan **balenaEtcher**.
2. Pilih image yang sudah diunduh.
3. Tancapkan card reader yang sudah berisi eMMC dan converter microSD.
4. Pilih target ke **USB card reader** (pastikan tidak ada flashdisk lain yang tertancap).
5. Klik **Flash**.
6. Tunggu proses selesai.

## Pengaturan Monitor (Jika Tidak Tampil di Layar)
1. Tancapkan card reader yang sudah berisi eMMC.
2. Abaikan notifikasi untuk format.
3. Buka disk boot.
4. Cari file bernama "boot" dan buka dengan Notepad++ atau notepad biasa.
5. Cari tulisan berikut:
   ```bash
   # 1366x768 without monitor data using generic information
   # setenv videoconfig "drm kms helper.edid firmware=edid/1366x766.bin"
   ```
6. **Hilangkan tanda pagar `#` sebelum `setenv`, lalu SAVE.**
7. Tancapkan kembali eMMC ke Odroid.

## Startup Pertama Odroid XU4
1. Pasang eMMC ke Odroid XU4.
2. Hubungkan **HDMI** ke monitor.
3. Tancapkan power, pastikan tegangan 5V.
4. Odroid akan menyala, mati, dan kemudian menyala kembali.
5. Tunggu sampai monitor menampilkan halaman welcome Ubuntu.
6. Hubungkan ke internet melalui **WIFI** atau **LAN**.

## Update dan Instalasi Driver
1. Buka terminal dan jalankan perintah berikut:
   ```bash
   sudo killall apt apt-get
   sudo rm /var/lib/apt/lists/lock
   sudo rm /var/cache/apt/archives/lock
   sudo rm /var/lib/dpkg/lock*
   sudo dpkg --configure -a
   sudo apt-get install libbluetooth-dev
   sudo apt update
   sudo apt upgrade
   sudo apt dist-upgrade
   sudo reboot
   ```

2. Setelah restart, buka terminal lagi (khusus Ubuntu 18) dan jalankan:
   ```bash
   sudo apt-get install mali-x11 --reinstall
   sudo apt nautilus
   ```

## Install xRDP (Untuk Akses Odroid via Windows)

### Ubuntu 18.04
1. Download [script installer xRDP](https://drive.google.com/file/d/1rYJgwwi9VV9FDyVVLv8ibpS__yaDSA0V/view?usp=sharing).
2. Pindahkan file script tersebut ke direktori **home**.
3. Buka terminal (tidak perlu `sudo su`).
4. Masuk ke direktori home dengan perintah:
   ```bash
   cd /home/odroid
   ```
4. Jalankan installer dengan perintah:
   ```bash
   bash xrdp-installer-1.1.sh
   ```
5. Masukkan password odroid
6. Tunggu proses instalasi hingga selesai.

### Ubuntu 16.04
1. Buka terminal.
2. Ketik perintah (dengan password: odroid):
   ```bash
   sudo su
   ```
3. Jalankan perintah berikut untuk menginstall xRDP:
   ```bash
   sudo apt-get install xrdp
   sudo apt-get update
   sudo apt-get install mate-core mate-desktop-environment mate-notification-daemon
   sudo sed -i.bak '/fi/a #xrdp multiple users configuration \n mate-session \n' /etc/xrdp/startwm.sh
   ```