# The Seven Deadly Sins — Panduan Install & Update (`v0.41.0`)

**Syarat Wajib:** Minecraft **`1.21.1`** dengan **NeoForge `21.1.268`**.  
Client dan server harus memakai JAR `The-Seven-Deadly-Sins` yang sama. Ada entitas dan senjata baru, jadi client lama **tidak bisa join** server 0.41.0.

| File | SHA-256 |
| :--- | :--- |
| `The-Seven-Deadly-Sins-1.21.1-0.41.0.jar` (63.084.080 byte) | `D0328E7F22899EE32DB8CA980BCC97EAC22F5ED25419C17DDBF8860D783471D3` |

---

## A. Sudah Punya Modpack (Update ke `v0.41.0`)

1. **Tutup Minecraft** dulu.
2. Download 2 file ini:
   - [**The-Seven-Deadly-Sins-1.21.1-0.41.0.jar**](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.41.0/The-Seven-Deadly-Sins-1.21.1-0.41.0.jar)
   - [**1_Client_And_Server.zip**](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.41.0/1_Client_And_Server.zip) (berisi 3 mod pembantu dan folder `config/`)
3. Buka folder profil Minecraft kamu *(di Modrinth: klik profil → ikon titik tiga → **Open folder**)*.
4. Masuk ke folder **`mods/`**:
   - **Hapus** file `The-Seven-Deadly-Sins-*.jar` yang lama *(dan `zylob*.jar` bila masih ada)*.
   - **Salin** `The-Seven-Deadly-Sins-1.21.1-0.41.0.jar` ke dalam `mods/`.
   - Dari zip, salin 3 mod pembantu ke `mods/` bila belum ada: `travelers_lantern-0.4.11-1.21.1-neoforge.jar`, `Craftable Saddle (1.21.1).jar`, `Craftable Horse Armors (1.21.1).jar`.
5. Dari zip, ekstrak isi folder **`config/`** ke folder `config/` profil kamu (pilih **Replace / Timpa**). Ini memperbarui config Epic Fight, Bountiful, wizard_samurai, dan beberapa mod lain.
6. Pastikan di `mods/` hanya ada **1 file** `The-Seven-Deadly-Sins-*.jar`, lalu jalankan game.

> **Reset progres quest:** hanya untuk save dari versi **sebelum** 0.39.0. Saat login pertama, progres quest, bounty, dan checklist lama direset sekali dan kampanye mulai dari Bab I. **Mastery Seal, skill node, guild rank, kamp yang sudah dibebaskan, dan Act tetap tersimpan.** Dari 0.39.0 tidak ada reset.

---

## B. Pemain Baru (Install dari Awal)

1. `1_Client_And_Server.zip` **bukan modpack lengkap** (hanya paket patch). Minta salinan profil modpack lengkap dari host dulu.
2. Impor profil itu: **Minecraft `1.21.1`** dengan **NeoForge `21.1.268`**.
3. Lalu ikuti bagian **A** di atas.

---

## Apa yang Baru di `v0.41.0` (sejak `v0.39.0`)
- **Kampanye Act I sampai III:** 12 bab, 115 misi, adegan sinematik dalam game (tahan SPASI untuk melewati), dan boss klimaks lewat Guild Steward (sneak + klik kanan).
  - **Act I** (Bab I-IV, 48 misi) ditutup epilog dua duel yang tidak selesai: **Hirara** lalu **Oni**. Act II baru terbuka setelah misi ke-14 Bab IV.
  - **Act II** (Bab V-VIII, 44 misi). Act III baru terbuka setelah **Envy** tumbang.
  - **Act III** (Bab IX-XII, 23 misi): dungeon Cataclysm, kutukan taktis, gauntlet, pengepungan, dan pertarungan terakhir.
  - Wither, Warden, Elder Guardian, Ender Dragon, Dark Doppelganger liar, dan boss Cataclysm hanyalah **Gatekeeper**: membunuhnya tidak membuka Act.
- **Hirara dan Oni sebagai sekutu AI** setelah duel masing-masing, dengan senjata sendiri (dua kipas maple dan kabut, serta odachi merah) dan model YSM yang dikirim server saat join.
- **Visual item 64x64:** semua senjata signature dan item SDS digambar ulang.
- **Anti-Vanilla Mode:** pukulan biasa di luar Battle Mode Epic Fight **tidak melukai** musuh. Tekan `R` (default) untuk masuk Battle Mode.
- **Boss gaya Sekiro:** 2 fase di Act I-II, 3 fase di Act III, mix-up Blue ke Red, feint, anti-spam, jendela Exposed untuk membalas. Pemain ber-HP penuh tidak bisa mati dari satu pukulan boss.
- **Satu skill tree, di Grimoire:** 3 cabang, mata uang Mastery Seal. Skill tree luar (Battleborn, Infernal Might, Dodge/Parry Reward, WOM Acrobat dan Prodigy, Awaken) ditutup.
- **4 kategori loot:** Mastery Seal, bahan forging, 8 relic aktif, dan consumable ritual.
- **3 mod pembantu:** Traveler's Lantern, Craftable Saddle, Craftable Horse Armors.

> Banyak isi baru ini belum diuji main penuh. Kalau ada bug, catat bab dan nomor misinya.

---

<details>
<summary><b>Opsi Otomatis: Update 1x Copy-Paste via Antigravity (Klik untuk buka)</b></summary>

Copy-paste prompt di bawah ini ke Antigravity di PC pemain:

```text
Update modpack Seven Deadly Sins saya dengan langkah ini, jangan menyentuh hal lain:
1. Cari profil Modrinth di %APPDATA%\ModrinthApp\profiles\ yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar". Jika ada lebih dari satu profil, tanyakan dulu mana yang dipakai.
2. Download ke %TEMP%\sds_patch_update\ dua file ini:
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.41.0/The-Seven-Deadly-Sins-1.21.1-0.41.0.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.41.0/1_Client_And_Server.zip
   lalu ekstrak zip di sana.
3. Di <Profile>\mods\ hapus HANYA file The-Seven-Deadly-Sins-*.jar lama (dan zylob*.jar jika ada, jangan sentuh mod .jar lain), lalu salin JAR baru ke situ. Salin juga tiga mod pembantu dari zip: travelers_lantern-0.4.11-1.21.1-neoforge.jar, "Craftable Saddle (1.21.1).jar", "Craftable Horse Armors (1.21.1).jar".
4. Salin dan timpa isi folder config\ dari zip ke <Profile>\config\ dengan struktur subfolder yang sama. Jangan hapus saves\, options.txt, shaderpacks, atau config mod lain.
5. Hapus %TEMP%\sds_patch_update\, pastikan tepat ada 1 file The-Seven-Deadly-Sins-*.jar di mods\, lalu laporkan hasilnya.
```

</details>