# Instalasi Ubuntu di Odroid XU-4

## Persiapan
1. **Siapkan eMMC**
2. **Siapkan card reader**
3. **Siapkan converter eMMC to microSD**
4. **Download [BalenaEtcher](https://www.balena.io/etcher/)**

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
1. Install dan jalankan **BalenaEtcher**.
![BalenaEtcher](https://img.utdstc.com/screen/482/355/482355a38061f7f7e2c94a1f556c847a550c4c647ecaedc5ceb3237d15b64f91:600)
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

## Setting LAN Static (Digunakan untuk Mengakses Odroid via LAN)

1. Buka **Network Connection** di Ubuntu.
2. Klik tanda ‘+’ di pojok kiri bawah.
3. Pilih **Connection Type: Ethernet** dan klik **Create**.
4. Pada tab **Ethernet**, isi **Connection Name** dengan “LAN”.
5. Pindah ke tab **IPv4 Settings**, ganti **Method** dari "Automatic" menjadi "Manual".
6. Klik **Add** dan isi sebagai berikut:
   - **Address**: `192.168.123.1`
   - **Netmask**: `255.255.255.0`
   - **Gateway**: (kosongkan).
7. Klik **Save** untuk menyimpan pengaturan.

> **Catatan**: Setelah setting ini, koneksi internet via LAN tidak akan berfungsi. Kamu harus menggunakan **WiFi** untuk akses internet.

---

## Cara Akses Odroid via Windows

1. **Setting IP laptop** agar bisa mengakses Odroid, lakukan sebagai berikut:
![SettingIP](https://www.gigantika.co.id/wp-content/uploads/2022/08/image-6.png)
   - Ubah IP Address laptop ke format **192.168.123.X**, di mana `X` adalah angka selain 1 (misalnya `192.168.123.17`).

2. Hubungkan kabel **LAN** ke Odroid.
3. Buka aplikasi **Remote Desktop Connection** di Windows (cari di search bar).
![RemoteDesktop](https://i.ytimg.com/vi/RHGYx921Q9I/maxresdefault.jpg)
4. Masukkan IP: `192.168.123.1`, lalu klik **Connect**.
5. Jika ada notifikasi keamanan, klik **YES**.
6. Akan muncul layar login. Masukkan:
   - **Username**: `odroid`
   - **Password**: `odroid`

7. Setelah login berhasil, tampilan Ubuntu di Odroid akan muncul di layar Windows kamu.
![Ubuntu](https://wiki.odroid.com/_media/odroid-xu4/application_note/software/screenshot_from_2018-03-20_15-08-47.png?w=400&tok=75b514)

## Install OpenCV pada Odroid dengan Ubuntu 16.04

1. Buka terminal dan jalankan perintah (dengan password: odroid):
   ```bash
   sudo su
   ```
2. Instalasi beberapa dependensi:
   ```bash
   sudo apt-get install build-essential
   sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
   sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
   ```
3. **Download [OpenCV 3.4.0](https://drive.google.com/file/d/1DgLnnZv24NkS3xoc8XDTd808jHg5sNuR/view?usp=sharing )**
4. Ekstrak file **opencv-3.4.0** di direktori `/home/odroid`.
5. Buka terminal dan masuk ke direktori **opencv**:
   ```bash
   cd /home/odroid/opencv-3.4.0
   mkdir build
   cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
   cmake -D CMAKE_BUILD_TYPE=Release -D OPENCV_GENERATE_PKGCONFIG=ON -D CMAKE_INSTALL_PREFIX=/usr/local ..
   make -j7
   sudo make install
   ```

## Install OpenCV pada Odroid dengan Ubuntu 18.04

1. Ekstrak file **opencv-3.4.0** di direktori `/home/odroid`.
2. Ekstrak file **opencv_contrib-3.4.0** di folder root.
3. Rename folder **opencv_contrib-3.4.0** menjadi **opencv_contrib-3.4.1**.
4. Buka terminal dan jalankan perintah:
   ```bash
   cd /home/odroid/opencv-3.4.0
   mkdir build
   cd build
   cmake -D CMAKE_BUILD_TYPE=RELEASE \
       -D CMAKE_INSTALL_PREFIX=/usr/local \
       -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib-3.4.1/modules \
       -D ENABLE_NEON=ON \
       -D ENABLE_VFPV3=ON \
       -D WITH_OPENCL=ON \
       -D WITH_JASPER=OFF \
       -D BUILD_TESTS=OFF \
       -D INSTALL_PYTHON_EXAMPLES=OFF \
       -D BUILD_EXAMPLES=OFF ..
   make -j4
   sudo make install
   sudo ldconfig
   ```
5. Turunkan versi compiler ubuntu
   ```bash
   apt-get install g++-5-multilib
   rm /usr/bin/gcc
   rm /usr/bin/g++
   ln -s /usr/bin/gcc-5 /usr/bin/gcc
   ln -s /usr/bin/g++-5 /usr/bin/g++
   ```

## Install darwin library
  ```bash
  sudo apt-get install g++
  sudo apt-get install manpages-dev
  sudo apt-get install libjpeg62-dev libncurses5-dev
  sudo apt-get install openssh-server
  sudo apt-get install subversion
  sudo apt-get install madplay
  sudo apt-get install guvcview
  ```