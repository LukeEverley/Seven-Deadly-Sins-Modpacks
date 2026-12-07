# The Seven Deadly Sins — Panduan Install & Update (`v0.39.0`)

**Syarat Wajib:** Minecraft **`1.21.1`** dengan **NeoForge `21.1.268`**.  
Client dan server harus memakai JAR `The-Seven-Deadly-Sins` yang sama. Protokol jaringan naik ke `4`, jadi client lama **tidak bisa join** server 0.39.0.

| File | SHA-256 |
| :--- | :--- |
| `The-Seven-Deadly-Sins-1.21.1-0.39.0.jar` (62.952.750 byte) | `FD61AFD664742E574264CA050F76D09907A5D6DFE8F0050C1B6BEAEDFFF05E69` |

---

## A. Sudah Punya Modpack (Update ke `v0.39.0`)

1. **Tutup Minecraft** dulu.
2. Download 2 file ini:
   - [**The-Seven-Deadly-Sins-1.21.1-0.39.0.jar**](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.39.0/The-Seven-Deadly-Sins-1.21.1-0.39.0.jar)
   - [**1_Client_And_Server.zip**](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.39.0/1_Client_And_Server.zip) (berisi 3 mod baru dan folder `config/`)
3. Buka folder profil Minecraft kamu *(di Modrinth: klik profil → ikon titik tiga → **Open folder**)*.
4. Masuk ke folder **`mods/`**:
   - **Hapus** file `The-Seven-Deadly-Sins-*.jar` yang lama *(dan `zylob*.jar` bila masih ada)*.
   - **Salin** `The-Seven-Deadly-Sins-1.21.1-0.39.0.jar` ke dalam `mods/`.
   - Dari zip, salin 3 mod baru ke `mods/`: `travelers_lantern-0.4.11-1.21.1-neoforge.jar`, `Craftable Saddle (1.21.1).jar`, `Craftable Horse Armors (1.21.1).jar`.
5. Dari zip, ekstrak isi folder **`config/`** ke folder `config/` profil kamu (pilih **Replace / Timpa**). Ini memperbarui config Epic Fight, Bountiful, wizard_samurai, dan beberapa mod lain.
6. Pastikan di `mods/` hanya ada **1 file** `The-Seven-Deadly-Sins-*.jar`, lalu jalankan game.

> **Reset progres quest Act I:** saat pertama kali login di 0.39.0, progres quest, bounty, dan checklist lama direset sekali dan Act I dimulai dari Bab I. **Mastery Seal, skill node, guild rank, kamp yang sudah dibebaskan, dan Act tetap tersimpan.**

---

## B. Pemain Baru (Install dari Awal)

1. Buat instance baru: **Minecraft `1.21.1`** dengan **NeoForge `21.1.268`**.
2. Download [**1_Client_And_Server.zip**](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.39.0/1_Client_And_Server.zip).
3. Ekstrak semua file `.jar` ke folder **`mods/`** yang kosong, dan folder `config/` ke profil. Zip ini sudah memuat JAR SDS `0.39.0` dan 3 mod baru.

---

## Apa yang Baru di `v0.39.0`
- **Kampanye Act I:** 4 bab, 46 misi, adegan sinematik dalam game (tahan SPASI untuk melewati), Cursed Totem, wave Night Ambush dan Shrine, serta boss klimaks tiap bab lewat Guild Steward.
- **Semua stance dan skill terbuka sejak Level 1.** Act II membuka Mastery Lv.2 dan Act III membuka Lv.3.
- **Skill Tree di Grimoire:** 3 cabang (Blade / Execution, Posture / Guard, Spirit / Support) dengan warna abu, emas, dan merah tua. Mata uangnya Mastery Seal, bukan XP.
- **8 relic aktif** dengan efek berbeda (posture, execution, pembersih Sin Corruption, Resolve, guard, koin dan Seal). 17 relic lain tidak lagi jatuh dan tanpa efek. Drop dikunci ke Mastery Seal, bahan forging, relic aktif, dan consumable ritual.
- **Boss Sin lebih sulit:** HP naik per Act, fase roar, mix-up Blue ke Red, anti-spam serangan, dan Battle Mode Epic Fight wajib untuk memukul musuh.
- **Mod baru:** Traveler's Lantern, Craftable Saddle, Craftable Horse Armors.

---

<details>
<summary><b>Opsi Otomatis: Update 1x Copy-Paste via Antigravity (Klik untuk buka)</b></summary>

Copy-paste prompt di bawah ini ke Antigravity di PC pemain:

```text
Update modpack Seven Deadly Sins saya dengan langkah ini, jangan menyentuh hal lain:
1. Cari profil Modrinth di %APPDATA%\ModrinthApp\profiles\ yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar". Jika ada lebih dari satu profil, tanyakan dulu mana yang dipakai.
2. Download ke %TEMP%\sds_patch_update\ dua file ini:
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.39.0/The-Seven-Deadly-Sins-1.21.1-0.39.0.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.39.0/1_Client_And_Server.zip
   lalu ekstrak zip di sana.
3. Di <Profile>\mods\ hapus HANYA file The-Seven-Deadly-Sins-*.jar lama (dan zylob*.jar jika ada, jangan sentuh mod .jar lain), lalu salin JAR baru ke situ. Salin juga tiga mod baru dari zip: travelers_lantern-0.4.11-1.21.1-neoforge.jar, "Craftable Saddle (1.21.1).jar", "Craftable Horse Armors (1.21.1).jar".
4. Salin dan timpa isi folder config\ dari zip ke <Profile>\config\ dengan struktur subfolder yang sama. Jangan hapus saves\, options.txt, shaderpacks, atau config mod lain.
5. Hapus %TEMP%\sds_patch_update\, pastikan tepat ada 1 file The-Seven-Deadly-Sins-*.jar di mods\, lalu laporkan hasilnya.
```

</details>