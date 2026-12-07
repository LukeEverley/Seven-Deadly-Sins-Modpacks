# The Seven Deadly Sins — Panduan Install & Update (`v0.45.0`)

**Syarat Wajib:** Minecraft **`1.21.1`** dengan **NeoForge `21.1.268`**.  
Client dan server harus memakai JAR `The-Seven-Deadly-Sins` yang sama. Versi mod berubah, jadi client lama **tidak bisa join** server 0.45.0.

| File | SHA-256 |
| :--- | :--- |
| `The-Seven-Deadly-Sins-1.21.1-0.45.0.jar` (63.319.155 byte) | `B937CFCF5DED3758D946F81B0C55E2B0372C769E9F824F8778B8D355DA7F9F1D` |

---

## A. Sudah Punya Modpack (Update ke `v0.45.0`)

1. **Tutup Minecraft** dulu.
2. Download 2 file ini:
   - [**The-Seven-Deadly-Sins-1.21.1-0.45.0.jar**](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.45.0/The-Seven-Deadly-Sins-1.21.1-0.45.0.jar)
   - [**1_Client_And_Server.zip**](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.45.0/1_Client_And_Server.zip) (berisi 3 mod pembantu dan folder `config/`)
3. Buka folder profil Minecraft kamu *(di Modrinth: klik profil → ikon titik tiga → **Open folder**)*.
4. Masuk ke folder **`mods/`**:
   - **Hapus** file `The-Seven-Deadly-Sins-*.jar` yang lama *(dan `zylob*.jar` bila masih ada)*.
   - **Salin** `The-Seven-Deadly-Sins-1.21.1-0.45.0.jar` ke dalam `mods/`.
   - Dari zip, salin 3 mod pembantu ke `mods/` bila belum ada: `travelers_lantern-0.4.11-1.21.1-neoforge.jar`, `Craftable Saddle (1.21.1).jar`, `Craftable Horse Armors (1.21.1).jar`.
5. Dari zip, ekstrak isi folder **`config/`** ke folder `config/` profil kamu (pilih **Replace / Timpa**). Ini memperbarui config Epic Fight, Bountiful, wizard_samurai, dan beberapa mod lain.
6. Pastikan di `mods/` hanya ada **1 file** `The-Seven-Deadly-Sins-*.jar`, lalu jalankan game.

> **Reset progres quest:** hanya untuk save dari versi **sebelum** 0.39.0. Saat login pertama, progres quest, bounty, dan checklist lama direset sekali dan kampanye mulai dari Bab I. **Mastery Seal, skill node, guild rank, kamp yang sudah dibebaskan, dan Act tetap tersimpan.** Dari 0.39.0 tidak ada reset.

---

## Keybind Seragam (Opsional, Disarankan)

Pakai keybind yang sama dengan host: [**options_preset_share.txt**](https://raw.githubusercontent.com/LukeEverley/Seven-Deadly-Sins-Modpacks/master/options_preset_share.txt). **Tutup Minecraft** dulu, simpan cadangan `options.txt`, lalu ganti **hanya baris yang diawali `key_`** dengan baris dari file itu. Jangan menimpa seluruh `options.txt`, supaya grafik dan suara kamu tidak berubah. Langkah ini sudah termasuk di opsi Antigravity di bawah.

| Aksi | Tombol | Aksi | Tombol |
| :--- | :--- | :--- | :--- |
| Battle Mode (Epic Fight) | `\` | Roda stance | `R` |
| Skill stance / Ultimate | `Z` / `X` | Cast Arcane / ganti | `C` / `Right Ctrl` |
| Dodge | `Left Alt` | Sneak | `Tab` |
| Grimoire / Menu SDS | `G` / `K` | Guiding Wind / tandai | `N` / `Tab+N` |
| Heal Resolve | `H` | Meditasi | `J` |
| Peta Xaero | `M` | Ping teman | `P` |
| Roda spell Iron's | `O` | Lentera | `Insert` |

> Di preset ini Battle Mode ada di tombol `\`.

---

## B. Pemain Baru (Install dari Awal)

1. `1_Client_And_Server.zip` **bukan modpack lengkap** (hanya paket patch). Minta salinan profil modpack lengkap dari host dulu.
2. Impor profil itu: **Minecraft `1.21.1`** dengan **NeoForge `21.1.268`**.
3. Lalu ikuti bagian **A** di atas.

---

## Apa yang Baru di `v0.45.0` (Wheel Baru & Tampilan Lebih Rapi)

**Stance wheel baru (tahan `R`)**
- Roda stance di tengah; skill stance ikut stance yang dipilih (`Z`).
- Panel kanan: pilih **Ultimate** (`X`). Pilihanmu tersimpan dan namanya tampil di bawah bar ULT.
- Kohaku punya panel **Magic** (`C`) di bawah Ultimate, plus 2 ultimate baru: **Sunfall** dan **Five Seals**.
- Tsukiko dan Naraku bisa memilih ultimate dari keempat stance-nya.
- Panel kiri berisi spell dari spell book (kalau dipakai). Panel yang kepanjangan bisa di-scroll.

**Perbaikan**
- Naraku dan Tsukiko: tiap stance sekarang punya basic attack sendiri.
- Teks tidak lagi terpotong di tengah kata, quest tracker lebih ringkas, tulisan di game dirapikan.
- Grimoire tidak lagi melar, halaman depan jadi sampul buku, skill tree muat satu layar, tab STANCES yang dobel dihapus.
- HUD editor lebih bersih; tekan `H` untuk menyembunyikan panelnya.
- Storyteller dan Guild Steward memakai model karakter (butuh Yes Steve Model).
- Pesan Battle Mode sekarang menampilkan tombol milikmu sendiri.

> Sudah lolos build dan tes otomatis, tetapi sebagian besar **belum diuji main**. Kalau ada yang janggal, kirim screenshot.

---

## Apa yang Baru di `v0.44.1` (Perbaikan Sebelum Uji Bareng)
- Musuh tidak lagi mundur (*backstep*) ke lava, air, api, atau blok magma.
- Musuh yang hanya tersentak tidak lagi tampil sebagai "GUARD BROKEN" dengan bar posture penuh.
- Obrolan api unggun dengan Hirara (untuk keepsake) sekarang juga bisa di Act III, selama Hirara masih hidup.

> Perbaikan ini sudah lolos build dan tes otomatis, tetapi **belum diuji main**.

---

## Apa yang Baru di `v0.44.0` (Tanda Tujuan, Satu Skill Tree)

**Tanda tujuan bareng teman** (pakai tombol Guiding Wind, `N`)
- Di peta dunia Xaero: `N` di atas titik tujuan untuk menandai, `Shift+N` untuk menghapus.
- Di dunia: `Sneak+N` ke arah blok untuk menandai, `Sneak+N` ke langit untuk menghapus.
- Pilar cahaya emas (milikmu) atau biru muda (teman). Guiding Wind ikut mengarah ke tandamu.
- Satu tanda per pemain, hilang saat sampai, keluar server, atau server restart.

**Skill & jurus**
- **Skill tree hanya ada di Grimoire.** Layar skill Epic Fight dan skill book membuka tab SKILLS. Hadiah bounty skill book dan ability stone dihapus.
- Tab TECHNIQUES jadi **daftar jurus**: pilih stance, dan untuk Kohaku pilih Arcane Art (termasuk Phoenix, Thousand Blades, Dimension Cut).
- Tombol ganti Arcane pindah ke **Right Ctrl** (`[` bentrok dengan Xaero).

**Senjata:** bilah katana, wakizashi, odachi, dan dagger ditebalkan supaya tidak tampak seperti garis saat gelap.

> Perubahan ini sudah lolos build dan tes otomatis, tetapi **belum diuji main**.

---

## Apa yang Baru di `v0.43.0` (Poles Tampilan & Rasa Main)

**Senjata 3D baru** (model pahat berlapis, bukan lagi gambar datar yang ditebalkan)
- Kohaku: Shrine Katana dan Wakizashi. Naraku: Bone Spine Odachi.
- Tsukiko: Moonlit Crescent Staff dan Star Chain Dagger.
- Hirara: Maple Fan dan Mist Fan. Oni: Crimson Odachi.
- Bagian api, kristal, dan urat darah menyala di tempat gelap.

**Ikon item baru:** Mastery Seal, 8 relic aktif, Sin Essence, 2 talisman, dan Pressed Crimson Maple.

**Stance, skill tree, dan HUD**
- **Empat stance Kohaku sekarang punya moveset berbeda** (sebelumnya dua stance terlihat sama). Counter antar stance ikut berubah.
- Tab SKILLS: peta bisa digeser dan di-scroll, ada tooltip dan emblem untuk tiap node.
- HUD editor: preset tata letak, garis bantu snap, dan lebih banyak widget yang bisa diatur.

> Perubahan ini sudah lolos build dan tes otomatis, tetapi **belum diuji main**. Kalau posisi senjata di tangan terlihat janggal, kirim screenshot.

---

## Apa yang Baru di `v0.42.3` (Perbaikan Musuh Adaptif)
- **Gelombang ke backline sekarang benar-benar berfungsi.** Di 0.42.1 dan 0.42.2 gelombang itu langsung hilang dan tidak melukai.
  - Teman yang menghadang: parry tepat waktu memberi hadiah Perfect Parry; menahan guard saja hanya menahan gelombang dan menambah guard posture.
- **Anti-spam di co-op:** dua pemain yang memukul bergantian tidak lagi mematikan auto-block dan Red Retaliation.
- **Heal jenderal:** sekarang 3 detik. Untuk menggagalkannya perlu **minimal 3 pukulan dan 45% posture**. Gagal heal hanya membuatnya tersentak, tanpa bonus damage.
- **Sin yang berkata "closes the distance!" punya jurus baru, Ravening Lunge** (glint biru, bisa di-parry).
- **Bawahan yang di-parry** menahan serangan 1 detik tanpa mundur, jadi riposte kamu kena.

> Perbaikan ini sudah lolos build dan tes otomatis, tetapi **belum diuji main**.

---

## Apa yang Baru di `v0.42.2` (Hotfix Join Server)
- **Fix *Internal server error* saat join server:** Memperbaiki `NullPointerException` di `BountifulCompletionWatcher` ketika membaca stat custom `bountiful:bounties_done` dari registry Minecraft 1.21.1.

---

## Apa yang Baru di `v0.42.1` (sejak `v0.42.0`)

**4-Tier Adaptive Enemy AI & Perbaikan Anti-Spam**
- **Tier 1 (Bawahan):** Tidak lagi bocor auto-block; menahan serangan 1 detik setelah kena Perfect Parry tanpa langsung merebut ulang Attack Token.
- **Tier 2 (Captain/Elite):** Auto-block spam + 1× *tactical backstep* di bawah 30% HP (pulih 15% posture, cek tepi jurang).
- **Tier 3 (General/Mini-Boss):** 1× **Heal Taktis 3 detik** di bawah 40% HP (+18% HP) yang bisa digagalkan dengan 3 pukulan dan 45% posture, memicu sentakan 1,5 detik.
- **Tier 4 (Sin Boss, Hirara & Oni):** Adaptasi 12 detik yang terlihat jelas (+ aura & callout) dari pola *Blue Glint* (mengecualikan Tsukiko, beku selama Naraku Aggro Pull), plus **gelombang jarak jauh pelan ke backline** yang bisa di-intercept & di-Parry Naraku untuk langsung memicu Aggro Pull 5 detik (atau di-Dodge Tsukiko).
- **Perbaikan bug spam counter:** Counter boss *Red Retaliation* kini terpisah per penyerang dari auto-block sehingga selalu menyala dengan adil di co-op.

---

## Apa yang Baru di `v0.42.0` (sejak `v0.41.0`)

**Perbaikan penting**
- **Progres tidak terhapus lagi saat server restart.** Di 0.41.0, stop server bisa menghapus quest, Mastery Seal, skill, dan Act.
- `/sds doctor` melaporkan apakah kaitan ke Epic Fight, YSM, Iron's Spells, PlayerRevive, dan Serene Seasons berjalan.

**Duel**
- Hirara, Oni, dan boss Sin punya jurus bernama: ancang-ancang dulu, damage mendarat saat tebasan kena.
- **Glint ketiga (kuning): sapuan rendah, hanya bisa dilompati.**
- Co-op: Perfect Parry Naraku menarik boss 5 detik. Pada boss yang posture-nya pecah, Naraku menahan, Tsukiko menandai, Kohaku mengeksekusi.
- Menumpuk blok atau kabur ke tempat tinggi tidak lagi aman di duel Hirara dan Oni.
- HUD duel ringkas: dua bar posture dan penanda glint. Arena diberi cincin sementara, dan deathblow boss punya jeda kamera serta satu suara baja.

**Cerita**
- Obrolan api unggun dengan Hirara di Act II memberi sebuah kenang-kenangan yang terbawa sampai akhir.
- Setelah perang usai muncul sebuah makam maple dengan Oni di sampingnya.
- Co-op: semua pemain di dekat jenderal kamp ikut memilih Spare atau Execute.
- **Boss Memories:** di Grimoire tab CHRONICLES, lawan lagi Sin yang sudah kamu kalahkan. Tidak memberi loot, Seal, atau progres.

**Ekonomi dan skill**
- **Tree Technique Point dihapus.** Semua poin (terpakai atau belum) kembali otomatis sebagai Mastery Seal (2 Seal per poin) saat login pertama.
- Charged Heavy terbuka sejak awal; Flurry dari Mastery Lv.2 dan Grandmaster dari Lv.3 (karakter tanpa kit mengikuti Act). Standoff Streak sekarang node di tab SKILLS.
- **Mastery Lv.3 punya dua pilihan yang saling menutup:** Edge (lonjakan damage) atau Stillness (cooldown lebih pendek, Resolve kembali). Tidak bisa diganti, pilih dengan hati-hati.
- Anti-farm: jenis musuh yang sama membayar penuh 5 kali per hari game, lalu berkurang, dan nol setelah 20.
- Bonus Seal untuk **kill pertama** tiap jenis musuh dan untuk menang **tanpa terkena** (pukulan terakhir harus jarak dekat).

> Isi 0.42.0 sudah lolos build dan tes otomatis, tetapi **belum diuji main**. Kalau ada bug, catat bab dan nomor misinya.

---

<details>
<summary><b>Opsi Otomatis: Update 1x Copy-Paste via Antigravity (Klik untuk buka)</b></summary>

Copy-paste prompt di bawah ini ke Antigravity di PC pemain:

```text
Update modpack Seven Deadly Sins saya dengan langkah ini, jangan menyentuh hal lain:
1. Cari profil Modrinth di %APPDATA%\ModrinthApp\profiles\ yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar". Jika ada lebih dari satu profil, tanyakan dulu mana yang dipakai.
2. Download ke %TEMP%\sds_patch_update\ dua file ini:
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.45.0/The-Seven-Deadly-Sins-1.21.1-0.45.0.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.45.0/1_Client_And_Server.zip
   lalu ekstrak zip di sana.
3. Di <Profile>\mods\ hapus HANYA file The-Seven-Deadly-Sins-*.jar lama (dan zylob*.jar jika ada, jangan sentuh mod .jar lain), lalu salin JAR baru ke situ. Salin juga tiga mod pembantu dari zip: travelers_lantern-0.4.11-1.21.1-neoforge.jar, "Craftable Saddle (1.21.1).jar", "Craftable Horse Armors (1.21.1).jar".
4. Salin dan timpa isi folder config\ dari zip ke <Profile>\config\ dengan struktur subfolder yang sama. Jangan hapus saves\, options.txt, shaderpacks, atau config mod lain.
5. Hapus %TEMP%\sds_patch_update\, pastikan tepat ada 1 file The-Seven-Deadly-Sins-*.jar di mods\, lalu laporkan hasilnya.
6. Pasang keybind: pastikan Minecraft tertutup, download https://raw.githubusercontent.com/LukeEverley/Seven-Deadly-Sins-Modpacks/master/options_preset_share.txt, salin <Profile>\options.txt menjadi options.txt.backup_keybind, lalu di <Profile>\options.txt ganti HANYA baris yang diawali "key_" dengan baris bernama sama dari file itu, dan tambahkan baris "key_" yang belum ada. Jangan mengubah baris lain (grafik, suara, bahasa). Jika options.txt belum ada, jalankan game sekali lalu ulangi langkah ini.
```

</details>