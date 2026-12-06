# The Seven Deadly Sins — Panduan Install & Update (`v0.38.0`)

**Syarat Wajib:** Minecraft **`1.21.1`** dengan **NeoForge `21.1.268`**.  
Client dan server harus memakai versi JAR `The-Seven-Deadly-Sins` yang sama.

---

## A. Sudah Punya Modpack (Update ke `v0.38.0`)

1. **Tutup Minecraft** dulu.
2. Download 2 file ini:
   - [**The-Seven-Deadly-Sins-1.21.1-0.38.0-sprint38-immersion.jar**](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.38.0/The-Seven-Deadly-Sins-1.21.1-0.38.0-sprint38-immersion.jar)
   - [**config_patch.zip**](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.38.0/config_patch.zip)
3. Buka folder profil Minecraft kamu *(di Modrinth: klik profil → ikon titik tiga → **Open folder**)*.
4. Masuk ke folder **`mods/`**:
   - **Hapus** file `The-Seven-Deadly-Sins-*.jar` yang lama *(dan `zylob*.jar` bila masih ada)*.
   - **Salin** `The-Seven-Deadly-Sins-1.21.1-0.38.0-sprint38-immersion.jar` ke dalam `mods/`.
5. Ekstrak **`config_patch.zip`** ke dalam folder **`config/`** profil kamu (pilih **Replace / Timpa** saat diminta — hanya menimpa 3 file: `uncraftingtable76.json`, `Veinminer/settings.json`, dan `bountiful/bountiful.json`).
6. Pastikan di folder `mods/` hanya ada **1 file** `The-Seven-Deadly-Sins-*.jar`, lalu jalankan game.

---

## B. Pemain Baru (Install dari Awal)

1. Buat instance baru: **Minecraft `1.21.1`** dengan **NeoForge `21.1.268`**.
2. Download Base Modpack: [**1_Client_And_Server.zip**](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.34.7/1_Client_And_Server.zip).
3. Ekstrak seluruh isi file `.jar` dari zip tersebut ke folder **`mods/`** yang kosong.
4. Lanjutkan dengan **Bagian A** di atas untuk mengganti JAR SDS ke `v0.38.0` dan memasang `config_patch.zip`.

---

## C. Untuk Host Server (Exaroton)

1. Backup world terlebih dahulu.
2. Hapus file `The-Seven-Deadly-Sins-*.jar` lama di `mods/`, lalu upload **`The-Seven-Deadly-Sins-1.21.1-0.38.0-sprint38-immersion.jar`**.
3. Timpa 3 file config dari **`config_patch.zip`** ke folder `config/` server (`uncraftingtable76.json`, `Veinminer/settings.json`, `bountiful/bountiful.json`).
4. Pastikan server memakai **NeoForge `21.1.268`**, lalu restart.

---

## Apa yang Baru di `v0.38.0`
- **4 Stance per Karakter** (Kohaku, Tsukiko, Naraku), sihir tanpa buku dengan 3D Magic Circle, dan Ultimate Energy.
- **Server-Side Progression:** stance, ultimate, boss Sin, dan item eksklusif terkunci rapi sesuai Act.
- **Hardcore Economy:** ore & peti lebih seimbang, kontrak Bountiful baru, dan koin Lightman's Currency.
- **Lethal Mode 2.0:** batas damage boss, Phase 2, dan Rekap Duel.
- **World Immersion:** kuil asli, persembahan, teh/feast, ambush malam, serta lore Hirara & The Oni.

---

<details>
<summary><b>Opsi Otomatis: Update 1x Copy-Paste via Antigravity (Klik untuk buka)</b></summary>

Copy-paste prompt di bawah ini ke Antigravity di PC pemain:

```text
Update modpack Seven Deadly Sins saya dengan langkah ini, jangan menyentuh hal lain:
1. Cari profil Modrinth di %APPDATA%\ModrinthApp\profiles\ yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar". Jika ada lebih dari satu profil, tanyakan dulu mana yang dipakai.
2. Download ke %TEMP%\sds_patch_update\ dua file ini:
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.38.0/The-Seven-Deadly-Sins-1.21.1-0.38.0-sprint38-immersion.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.38.0/config_patch.zip
   lalu ekstrak config_patch.zip di sana.
3. Di <Profile>\mods\ hapus HANYA file The-Seven-Deadly-Sins-*.jar lama (dan zylob*.jar jika ada, jangan sentuh mod .jar lain), lalu salin JAR baru ke situ.
4. Salin dan timpa tiga file config ke <Profile>\config\ dengan struktur subfolder yang sama: uncraftingtable76.json, Veinminer\settings.json, bountiful\bountiful.json. Jangan hapus saves\, options.txt, shaderpacks, atau config mod lain.
5. Hapus %TEMP%\sds_patch_update\, pastikan tepat ada 1 file The-Seven-Deadly-Sins-*.jar di mods\, lalu laporkan hasilnya.
```

</details>