# Download & Update (Patch v21)

## 1. Download

### ⬇️ [Mod utama](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.56.1/The-Seven-Deadly-Sins-1.21.1-0.56.1.jar)
### Mod tambahan (7 file, taruh semuanya di `mods`)
- [Apotheosis-1.21.1-8.9.0.jar](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/Apotheosis-1.21.1-8.9.0.jar)
- [apothic_category_compat-2.1.0.jar](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/apothic_category_compat-2.1.0.jar)
- [irons_apothic-2.2.8.jar](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/irons_apothic-2.2.8.jar)
- [irons_jewelry-1.21.1-2.0.2.jar](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/irons_jewelry-1.21.1-2.0.2.jar)
- [atlas_api-1.21.1-1.2.0.jar](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/atlas_api-1.21.1-1.2.0.jar)
- [spartan_weaponry_unofficial-1.2.4-1.21.1.jar](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/spartan_weaponry_unofficial-1.2.4-1.21.1.jar)
- [sword_soaring-21.14.2.5-mc1.21.1-neoforge-ef21.17.jar](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.54.0/sword_soaring-21.14.2.5-mc1.21.1-neoforge-ef21.17.jar) (Sword Soaring untuk Epic Fight 21.17, wajib; mod asli oleh P1nero dan Merlin204: https://modrinth.com/mod/epic-fight-sword-soaring)

## 2. Pasang

1. **Tutup Minecraft.**
2. Buka folder profil:
   - **Modrinth:** klik profil, titik tiga, **Open folder**.
   - **CurseForge:** klik profil, titik tiga, **Open Folder**.
   - **TLauncher:** buka `%APPDATA%\.minecraft` (atau `%APPDATA%\.minecraft\versions\<nama-profil>` kalau opsi folder terpisah aktif).
3. Di folder `mods`, **hapus** file `The-Seven-Deadly-Sins` yang lama, lalu masukkan **Mod utama** yang baru.
4. Unduh ketujuh **Mod tambahan** di atas dan salin ke `mods` (lewati yang sudah ada). Config tidak perlu diubah. Kalau game minta mod lain (misalnya Invincible atau mod Epic Fight lain), lengkapi lewat [Release 1](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/release-1): impor paketnya, lalu jalankan `SDS-Lengkapi-Mod.bat`.
5. Jalankan game.

Semua pemain harus pakai patch yang sama, kalau tidak, tidak bisa join.

Tidak perlu resource pack apa pun. Kalau masih ada pack Shioh yang aktif, matikan di **Options**, **Resource Packs**.

---

<details>
<summary><b>Malas manual? Biar Antigravity yang pasang (klik)</b></summary>

Tutup Minecraft, lalu salin semua teks di bawah ke Antigravity. Keybind host ikut terpasang.

```text
Update modpack Seven Deadly Sins saya dengan langkah ini, jangan menyentuh hal lain:
1. Cari folder profil Minecraft yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar" di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu di mana pun, berhenti dan tanyakan folder Minecraft saya.
2. Download ke %TEMP%\sds_patch_update\ file-file ini:
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.56.1/The-Seven-Deadly-Sins-1.21.1-0.56.1.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/Apotheosis-1.21.1-8.9.0.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/apothic_category_compat-2.1.0.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/irons_apothic-2.2.8.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/irons_jewelry-1.21.1-2.0.2.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/atlas_api-1.21.1-1.2.0.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.53.0/spartan_weaponry_unofficial-1.2.4-1.21.1.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.54.0/sword_soaring-21.14.2.5-mc1.21.1-neoforge-ef21.17.jar
3. Di <Profile>\mods\ hapus HANYA file The-Seven-Deadly-Sins-*.jar lama (dan zylob*.jar jika ada, jangan sentuh mod .jar lain), lalu salin JAR baru ke situ. Salin juga ketujuh mod tambahan di atas ke <Profile>\mods\ (lewati yang sudah ada di situ dengan nama sama).
4. Jangan mengubah isi config\ (patch ini tidak membawa config).
5. Hapus %TEMP%\sds_patch_update\, pastikan tepat ada 1 file The-Seven-Deadly-Sins-*.jar di mods\, lalu laporkan hasilnya.
6. Pasang keybind: download https://raw.githubusercontent.com/LukeEverley/Seven-Deadly-Sins-Modpacks/master/options_preset_share.txt, salin <Profile>\options.txt menjadi options.txt.backup_keybind, lalu di <Profile>\options.txt ganti HANYA baris yang diawali "key_" dengan baris bernama sama dari file itu, dan tambahkan baris "key_" yang belum ada. Jangan mengubah baris lain. Jika options.txt belum ada, jalankan game sekali lalu ulangi langkah ini.
```

</details>

<details>
<summary><b>Pasang / update keybind saja lewat Antigravity (klik)</b></summary>

Tutup Minecraft, lalu salin teks di bawah ke Antigravity. Hanya tombol (`key_`) yang diubah; grafis, audio, dan setelan lain tetap aman.

```text
Pasang keybind host Seven Deadly Sins ke Minecraft saya dengan langkah ini, jangan menyentuh mod, config, saves, atau setelan lain:
1. Cari folder profil Minecraft yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar" di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu di mana pun, berhenti dan tanyakan folder Minecraft saya.
2. Download https://raw.githubusercontent.com/LukeEverley/Seven-Deadly-Sins-Modpacks/master/options_preset_share.txt ke %TEMP%\sds_keybind.txt.
3. Cek <Profile>\options.txt. Jika belum ada, berhenti dan minta saya jalankan Minecraft sekali dulu lalu ulangi. Jika sudah ada, salin menjadi <Profile>\options.txt.backup_keybind.
4. Di <Profile>\options.txt, ganti HANYA baris yang diawali "key_" dengan nilai dari %TEMP%\sds_keybind.txt untuk nama tombol yang sama, dan tambahkan baris "key_" dari file itu yang belum ada. Jangan mengubah baris grafis, audio, bahasa, atau baris lain.
5. Hapus %TEMP%\sds_keybind.txt lalu laporkan jumlah tombol yang diperbarui dan ditambahkan.
```

</details>

<details>
<summary><b>Tombol penting (klik)</b></summary>

| Aksi | Tombol |
| :--- | :--- |
| Battle Mode | `\` |
| Roda stance dan pilih ultimate | tahan `R` |
| Skill / Ultimate / Sihir | `Z` / `X` / `C` |
| Dodge / Sneak | `Left Alt` / `Tab` |
| Grimoire / Menu | `G` / `K` |
| Tandai tujuan | `N` di peta, `Tab+N` di dunia |

</details>

<details>
<summary><b>Baru pertama kali main (klik)</b></summary>

Jangan ikuti langkah update di atas dulu. Setelah modpack terpasang, baru jalankan langkah update di atas supaya patch-nya yang terbaru.

### Pakai Modrinth
Buka [Release 1: Modpack Lengkap](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/release-1), pilih paket Low PC atau High PC, impor `.mrpack`, lalu jalankan `SDS-Lengkapi-Mod.bat`.

### Pakai TLauncher (atau launcher manual)
1. Siapkan versi **NeoForge 1.21.1** (versi `21.1.268` disarankan; aktifkan opsi *folder terpisah per versi* supaya tidak bentrok dengan mod lain, dan atur RAM minimal 6 GB). Kalau NeoForge bawaan TLauncher terlalu lama dan gagal memuat mod, pasang NeoForge `21.1.268` lewat installer resmi NeoForge ke `%APPDATA%\.minecraft`, lalu pilih versinya di TLauncher.
2. Tutup Minecraft, lalu salin semua teks di bawah ke **Antigravity**:

```text
Pasang baru modpack Seven Deadly Sins untuk TLauncher / folder manual dengan langkah ini, jangan menyentuh profil atau file lain:
1. Cek folder profil di %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\* (khususnya versi NeoForge 1.21.1), lalu tanyakan dulu ke saya:
   - Folder profil mana yang mau dipakai sebagai <Profile>
   - Pilih paket Low PC (tanpa shader/efek berat) atau High PC (lengkap dengan shader)
2. Setelah saya jawab, download ke %TEMP%\sds_fresh_install\ dua file dari Release 1:
   - Paket pilihan:
     - Low PC: https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/SDS-Low-PC.mrpack
     - High PC: https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/SDS-High-PC.mrpack
   - Pelengkap CurseForge: https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/SDS-Lengkapi-Mod.bat
3. Ekstrak file .mrpack (format ZIP) ke %TEMP%\sds_fresh_install\pack\:
   - Salin seluruh isi overrides\config\ ke <Profile>\config\ (timpa jika sudah ada).
   - Untuk overrides\options.txt: jika <Profile>\options.txt belum ada, salin langsung; jika sudah ada, backup dulu ke options.txt.backup_sds lalu ganti/tambahkan hanya baris "key_" dari overrides\options.txt.
   - Baca modrinth.index.json, lalu untuk setiap entri di files[] yang env.client bukan "unsupported", download dari downloads[0] ke <Profile>\<path> (buat folder induk otomatis). Lewati file yang sudah ada dengan SHA-1 cocok; cek SHA-1 setiap file yang diunduh.
4. Set environment variable SDS_PROFILE=<Profile> lalu jalankan SDS-Lengkapi-Mod.bat (kirim Enter ke stdin agar tidak berhenti di pause) supaya sisa mod CurseForge terunduh otomatis ke <Profile>\mods\.
5. Cek apakah <Profile>\mods\cdmoveset-2.0-neoforge1.21.1.jar sudah ada. Jika belum, tampilkan link https://www.curseforge.com/minecraft/mc-mods/epic-fight-resurrection-fork/files/7927181 dan buka folder <Profile>\mods\ agar saya tinggal klik Download dan taruh 1 file itu ke sana.
6. Pastikan <Profile>\mods\ berisi The-Seven-Deadly-Sins-1.21.1-0.45.1.jar. Hapus %TEMP%\sds_fresh_install\, lalu laporkan jumlah mod yang terpasang dan apakah ada file yang gagal diunduh.
```

</details>
