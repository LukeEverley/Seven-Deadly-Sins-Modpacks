# The Seven Deadly Sins: Update Guide

**WAJIB: Minecraft 1.21.1 dengan NeoForge `21.1.268`. JANGAN pakai `21.1.267` atau versi lain: server akan menolak koneksi.**

## INSTRUKSI EKSEKUSI OTOMATIS UNTUK ANTIGRAVITY (PC pemain)

**Teman:** unduh file `UPDATE_GUIDE.md` ini, berikan ke Antigravity, lalu tulis: "Jalankan instruksi di file ini."

Antigravity, ikuti berurutan. Ini hanya untuk PC pemain, **bukan** server.

1. Cari folder instance Minecraft 1.21.1 NeoForge yang berisi `mods/` (CurseForge: `%USERPROFILE%\curseforge\minecraft\Instances\*`; Modrinth: `%APPDATA%\ModrinthApp\profiles\*`). Tampilkan path yang ditemukan dan **minta pemilik PC mengonfirmasi** satu path. Jangan menebak.
2. Pastikan Minecraft sudah ditutup. **Cek versi NeoForge instance: harus `21.1.268`.** Kalau berbeda (misalnya `21.1.267`), minta pemilik PC menggantinya di launcher (CurseForge/Modrinth) sebelum lanjut.
3. Isi `$instance` dengan path itu, lalu jalankan script PowerShell di bawah apa adanya. Script mengunduh dan memverifikasi dulu; `mods/` baru disentuh setelah zip cocok.
4. Jika ada error, **berhenti** dan laporkan pesannya. Jangan mengubah hash, jangan mengunduh dari sumber lain, jangan menjalankan JAR.
5. Laporkan hasilnya, termasuk daftar JAR di `mods_backup_lama*` yang tidak ada di pack (mungkin mod pribadi pemain). Jangan kembalikan tanpa persetujuan pemain, dan jangan pernah kembalikan JAR SDS lama, `zylob*.jar`, atau mod di bagian 3.
6. **Mod Wajib Dihapus:** `zylob*.jar` (membuat server crash / gagal join), semua `The-Seven-Deadly-Sins-*.jar` lama, dan semua mod di bagian 3. Tidak boleh ada di `mods/`.

Direct Download URL:

- https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.34.7/1_Client_And_Server.zip

```powershell
$instance = "ISI_PATH_INSTANCE"
$ErrorActionPreference = 'Stop'
$ProgressPreference = 'SilentlyContinue'
$base = 'https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.34.7'
$packs = [ordered]@{
  '1_Client_And_Server.zip' = '8c296c9c46cd9be934ceb517634134103b988e76afa1b467400fd7fc554d3710'
}
$sds = 'The-Seven-Deadly-Sins-1.21.1-0.34.7-sprint34h-grimoire.jar'
$sdsHash = 'd40f5e1a2d1a247e0f32b1322c68c62800d4c7c29430fabf10b375063b4d4304'
$mods = Join-Path $instance 'mods'
if (-not (Test-Path -LiteralPath $mods)) { throw "Folder mods tidak ditemukan: $mods" }
$tmp = Join-Path $env:TEMP ('sds_' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $tmp | Out-Null
try {
  foreach ($name in $packs.Keys) {
    $zip = Join-Path $tmp $name
    Invoke-WebRequest -UseBasicParsing -Uri "$base/$name" -OutFile $zip
    if ((Get-FileHash -LiteralPath $zip).Hash -ne $packs[$name]) { throw "SHA-256 salah: $name" }
  }
  $backup = Join-Path $instance 'mods_backup_lama'
  if (Test-Path -LiteralPath $backup) { $backup = "${backup}_$(Get-Date -Format yyyyMMdd_HHmmss)" }
  New-Item -ItemType Directory -Path $backup | Out-Null
  Get-ChildItem -LiteralPath $mods -Force | ForEach-Object { Move-Item -LiteralPath $_.FullName -Destination $backup }
  Add-Type -AssemblyName System.IO.Compression.FileSystem
  foreach ($name in $packs.Keys) {
    [IO.Compression.ZipFile]::ExtractToDirectory((Join-Path $tmp $name), $mods)
  }
} finally {
  Remove-Item -LiteralPath $tmp -Recurse -Force
}
$jars = @(Get-ChildItem -LiteralPath $mods -Filter *.jar)
$sdsJars = @($jars | Where-Object Name -like 'The-Seven-Deadly-Sins-*')
if ($jars.Count -ne 47) { throw "Jumlah JAR $($jars.Count), seharusnya 47" }
if (@($jars | Where-Object Name -like 'zylob*').Count) { throw 'zylob masih ada di mods' }
if ($sdsJars.Count -ne 1 -or $sdsJars[0].Name -ne $sds) { throw 'JAR SDS salah atau ganda' }
if ((Get-FileHash -LiteralPath $sdsJars[0].FullName).Hash -ne $sdsHash) { throw 'SHA-256 SDS salah' }
"OK: 47 JAR, SDS cocok. Backup: $backup"
```

Hasil yang benar: 47 JAR (semua Client & Server), tanpa `zylob`, SHA-256 JAR SDS (`kitsune_sds`) sama dengan yang harus dipasang di server.

```yaml
patch:
  version: "0.34.7-sprint34h-grimoire"
  date: "2026-12-06"
  minecraft: "1.21.1"
  neoforge: "21.1.268"
  java: 21
sds_jar:
  file: "The-Seven-Deadly-Sins-1.21.1-0.34.7-sprint34h-grimoire.jar"
  sha256: "d40f5e1a2d1a247e0f32b1322c68c62800d4c7c29430fabf10b375063b4d4304"
folders:
  client_and_server: { path: "1_Client_And_Server", jars: 47 }
  client_only: { path: "2_Client_Only", jars: 0 }
  server_only: { path: "3_Server_Only", jars: 0 }
```

## Pasang di mana

| Folder | PC pemain | Server Exaroton |
| :--- | :--- | :--- |
| `1_Client_And_Server/` | Ya | Ya |
| `2_Client_Only/` | Ya | **Tidak** |
| `3_Server_Only/` | **Tidak** | Ya |

## 1. Changelog

- **0.34.7:** Grimoire: Path of the Blade, ritus harian hari ini, Sin Corruption, bait kenangan Ritual Hening, dan petunjuk Guiding Wind kini tampil, termasuk di dedicated server (sebelumnya data Living World tidak pernah dikirim ke client). Judul, nama karakter, daftar Seven Sins, dan deskripsi tidak lagi terpotong di GUI Scale besar. Client dan server wajib 0.34.7.
- **0.34.6:** Menahan guard Epic Fight tidak lagi membuat kebal: perfect parry hanya sesaat setelah guard diangkat, tidak berlaku untuk serangan merah. Jatuh, lava, dan tenggelam tidak bisa di-dodge atau di-parry. Makanan bernama *bowl* bisa dimakan semua karakter. Client dan server wajib 0.34.6.
- **0.34.5:** Tooltip relik kini hanya menampilkan efek yang benar-benar aktif saat ditempel di Anvil. Tooltip baru untuk Sin Essence, Bounty Crest, Bamboo Strike Stand, dan pemilik senjata. Bamboo Strike Stand kini jatuh saat dihancurkan. Scroll tidak lagi mengaku tercatat di Grimoire. Client dan server wajib 0.34.5.
- **0.34.4:** Perapian pra-playtest. Area kuil kini tetap terlindungi setelah restart (kuil yang dibuat sebelum 0.34.4 harus dibuat ulang lewat perintah `/sds`). Prompt berlutut, ritual, ritus harian, dan proteksi kini mengikuti bahasa game (Inggris/Indonesia). Letterbox, bait ritual, dan flute memudar halus. Renungan air tidak lagi mengulang chat. Client dan server wajib 0.34.4.
- **0.34.3:** Suara khas baru: cabut pedang, nōtō, tebasan fatal, dan shakuhachi (Kohaku); sutra saat dodge dan koto di Sanctuary (Tsukiko); ayunan odachi, dentang besi, dan shamisen (Naraku); flute di Ritual Hening dan kartu judul. Suara ganti stance tidak lagi dobel. Client dan server wajib 0.34.3.
- **0.34.2:** Ritual Hening kini jalan utama. Perfect parry/dodge, refleksi, dan talisman hanya mengurangi 10 Corruption; stance Sanctuary pasif 0,5 per detik; ritus harian -5. Client dan server wajib 0.34.2.
- **0.34.1:** Sin Corruption kini tersimpan lewat relog dan restart; pilihan berlutut selalu mengenai nama di layar; mob biasa tidak lagi berlutut. Client dan server wajib sama-sama memakai 0.34.1 atau lebih baru.
- **Beban Pedang.** General camp, boss Sin, dan Warden sekarang berlutut sebelum jatuh. Pemukul terakhir memilih **[Y] Tuntaskan** atau **[N] Sarungkan** (10 detik; diam = musuh gugur tanpa mencatat pilihan). Quest dan loot tetap dibagi ke tim.
- **Path of the Blade.** Tuntaskan: Sin Corruption +8, serangan sampai +10%. Sarungkan: Sin Corruption hanya -2, kerusakan posture berkurang sampai 20%.
- **Ritual Hening.** Tahan **[J]** dekat campfire menyala, soul lantern, atau kuil, di luar combat. Corruption luruh dan satu bait kenangan Kohaku dan Hirara muncul (bertambah tiap chapter).
- **Makan tidak lagi mengurangi Sin Corruption.**
- **Anti-grind.** Mob Awakened liar di luar camp: crest 10%, tanpa Sin Essence dan relic. Musuh camp tetap penuh.
- **Proteksi blok** di radius 40 blok camp aktif dan di area kuil.
- **4 ritual harian** (jongkok + klik kanan sambil memegang makanan; sekali per hari Minecraft; tanpa Guild XP):

| Quest | Dipakai ke | Contoh item (fallback vanilla) |
| :--- | :--- | :--- |
| Persembahan Kuil | soul lantern, soul campfire, area kuil | sake sakura, baozi (apel) |
| Jamuan Dojo (butuh teman dalam 8 blok) | campfire menyala | beef stew, udon (steak) |
| Bubur untuk Desa | villager | laba congee (mushroom stew) |
| Teh Sebelum Duel | campfire menyala | barley tea (honey bottle) |

Tombol Y, N, dan J bisa diganti di Options > Controls.

## 2. Daftar Mod

Status dibandingkan dengan patch sebelumnya: **Update** = JAR SDS 0.34.7 (ganti SDS versi 0.34.6 ke bawah); **Tetap** = file dan SHA-256 sama dengan daftar panduan 0.34.7 sebelumnya. Tidak ada mod **Baru**. Pemain yang memasang dari nol tetap butuh semua baris.

### 2a. Client & Server (47 JAR)

| # | Nama File | Kategori | Status | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `awakenedmobs-1.1.6-neoforge-1.21.1.jar` | Client & Server | Tetap | `dde2d97dec25711738bde5ea7608c7d152f8ef2e869f60c6f446c19b87d329e1` |
| 2 | `barbequesdelight-1.3.0.jar` | Client & Server | Tetap | `fce559ad8c0964cf4e3bfd9fc03fc2ab87bebc31e446968c87d3876a86f23f7e` |
| 3 | `bef-21.0.1.jar` | Client & Server | Tetap | `dfb1da79b8c2f74ec7481e2a16a7198c5aba79611db6a44ef9fa0b6d652ee418` |
| 4 | `cdmoveset-2.0-neoforge1.21.1.jar` | Client & Server | Tetap | `ee77ee6b704a256f0dab621d1c5d387f2ddb129eb7a00523a998c396f854603d` |
| 5 | `chefsdelight-1.0.6.jar` | Client & Server | Tetap | `e89ccae883669019178c4c157489dff68382e6f9001b8067f1cee06b5b8b4ba2` |
| 6 | `CombatEvolution-2.3.3.1-NeoForge-1.21.1.jar` | Client & Server | Tetap | `0f3aa2ce3a7e3dfe2aa4ba9b4b2a24592cd4561c08b06d7129faa097d17b2ed5` |
| 7 | `cuisinedelight-1.2.10.jar` | Client & Server | Tetap | `3c40a659da59112972f0d370826f8bfaccdd77a68fe6f7a25c0ab7ab42499e64` |
| 8 | `culturaldelights-1.21.1-0.19.8.jar` | Client & Server | Tetap | `3d9a370d90faa6d9e9437f6aefd87158fa8890ef60a16037b565fe3d4f2e77fc` |
| 9 | `displaydelight-1.7.0.jar` | Client & Server | Tetap | `4a77575139aa2fd1e1887243461e4f5cf1a532ac0a3a4d3a80c469d07a6df55c` |
| 10 | `dodge_parry_reward-1.21.1-1.0.0.jar` | Client & Server | Tetap | `7b509be61164c964fea93d1ace76ee4ba48ccad9dcc8e898a591b0588a4f1939` |
| 11 | `droppable-21.1.2.jar` | Client & Server | Tetap | `3ee927c6ea93fe064f3914619f508d66de25b9515a35252273497e84bf4ac0e8` |
| 12 | `EF-ExtendedDatapacks-2.5.6-1.21.1-NeoForge.jar` | Client & Server | Tetap | `c16708545aeefe22347f037fb164d57ae52ec937a06033bdfec16972e0caa614` |
| 13 | `efprogressivediff-1.2.2.jar` | Client & Server | Tetap | `17a86e2e319b612094a1ee960fb96d58734f3a55bce32555ad574c36b7b1c59a` |
| 14 | `epic_api-21.3.1.jar` | Client & Server | Tetap | `be644e8365287bb90d399e441d8aa6972328c3b95c573ad41e541b65fcb25dd2` |
| 15 | `epicfight_awaken-1.2.8-neoforge-1.21.1.jar` | Client & Server | Tetap | `19e078dde3fe88ceb57decf64c01ec9946ac98ddb0be9dbb483a191f6ce90867` |
| 16 | `epicfight_globalstun-1.21.1-1.1.jar` | Client & Server | Tetap | `197b2da446976bb3d6dcd4ea48a13a1b46529356fbed27b649d07a2541c29615` |
| 17 | `epic-fight-21.17.3.1-mc1.21.1-neoforge.jar` | Client & Server | Tetap | `8b882554cf10086398340fbdc741819ee72a801a3adce516c7f4768326a39526` |
| 18 | `Epicfight-ClashBlade-1.21.1-2.1.jar` | Client & Server | Tetap | `cc6735962a1fa52b34ddf17428d1431723c1005153e32e4a39c855f9cfac60d1` |
| 19 | `epic-fight-dawn-day-21.17.1.2.1-mc1.21.1-neoforge.jar` | Client & Server | Tetap | `e697d513b0d89204b38e77a6cb9b0126102550ebe3fd09a9748026eb5c5c8295` |
| 20 | `epicfight-extra-neoforge1.21.1-1.2.2.jar` | Client & Server | Tetap | `6e5211195cd894c5ac8bda0ae7189835cd5c63765ccd4704f3d6c04338af0a28` |
| 21 | `epicfight-posture-integration-neoforge-1.21.1-3.3.0.jar` | Client & Server | Tetap | `0d9a332f3856740c033099fb361f6a55cc39ccc2ecc8a0a70a6addd9c57bd1e0` |
| 22 | `epicfight-skilltree-neoforge-21.3.3-1.21.1.jar` | Client & Server | Tetap | `6943cb5ebc50d34a929bf937f87795e72899caad5d6041a6bd79a6d2d6515dc7` |
| 23 | `expandeddelight-0.1.4.jar` | Client & Server | Tetap | `35e9f833432a7a7d25c24e85289a6f58e2cbe2e1cf43b9c0cfef7d5752d04394` |
| 24 | `FarmersDelight-1.21.1-1.3.4.jar` | Client & Server | Tetap | `139ad7696462c89c03eea463f805abffa552526c5dadaadae221dd9624cb197c` |
| 25 | `fruitsdelight-1.2.14-2.jar` | Client & Server | Tetap | `885a9c538e5905bd0266406d23ffb3c9de60969abff8bc78381d31cfa3e1ef61` |
| 26 | `geckolib-neoforge-1.21.1-4.9.6.jar` | Client & Server | Tetap | `f1d8bb6beb736d566e1ef5f9cf53ffe32d820668c79ca4599c856c61f4aed9ee` |
| 27 | `impactful-21.16.2+-neoforge1.21.1.jar` | Client & Server (perlu dicek) | Tetap | `49ec7dbdc08da05813913c48489f74140871decffa0a7fc6dd7cd83fe1bdb6b6` |
| 28 | `invincible-21.15.8.2-mc1.21.1-neoforge.jar` | Client & Server | Tetap | `59ecde959881f679c3c2d94771d44e5e5376bfd8b1a144288063f4deb2b8c9f5` |
| 29 | `kaleidoscope_compat-2.9.7-neoforge+mc1.21.1-Patch.2.jar` | Client & Server | Tetap | `9876abc5bba1eaa06ea0c4ef140d1eb3b5a8fe9fa17150392a63e0449bc9eb34` |
| 30 | `kaleidoscope_ImmersiveEating-neoforge1.21.1-1.5.6.jar` | Client & Server (perlu dicek) | Tetap | `592f9752bb4c71d4e7d8ee5f220cac7c5748412bc3b430079e01cf1bb0e1d635` |
| 31 | `kaleidoscopecookery-1.7.0-neoforge-mc1.21.1.jar` | Client & Server | Tetap | `49f61b54e38298d90bccd22d23af4ae2a43a5c260c97f2c90941845f11bd0aff` |
| 32 | `kaleidoscopetavern-1.2.0-neoforge+mc1.21.1.jar` | Client & Server | Tetap | `03f35e1e614953b22cd1f5e34345613f3a6a283bf1b1c99659b57d58970edeff` |
| 33 | `mcw-bridges-3.1.2-mc1.21.1neoforge.jar` | Client & Server | Tetap | `070b817d3282760d9789b22ce13779613c8b558e02012fd5884d343175d88fd9` |
| 34 | `mcw-doors-1.1.5-mc1.21.1neoforge.jar` | Client & Server | Tetap | `87261e309f5e10c9910169d5acbba613cab3a2d2270698b0bd47e657a45b0518` |
| 35 | `mcw-furniture-3.4.1-mc1.21.1neoforge.jar` | Client & Server | Tetap | `819fda8059b210e9de8b9275c8b8e0d931054af5a5ad47771c72d9fd4ab85e88` |
| 36 | `mcw-lights-1.1.5-mc1.21.1neoforge.jar` | Client & Server | Tetap | `b27cd68a7673874b0f6d765bdef2a022666cc07ca0e5057209a16d1a535da9e4` |
| 37 | `mcw-mcwfences-1.2.1-mc1.21.1neoforge.jar` | Client & Server | Tetap | `e4b0e5a5b67decc2285e71f017fb4f60284796fa0838de3edeaf6b7cb0395735` |
| 38 | `mcw-mcwpaths-1.1.1-mc1.21.1neoforge.jar` | Client & Server | Tetap | `f04b51518f75c8a7d5fe1be5589dbcb8a7b0d4f67373ca903578804d971b1286` |
| 39 | `mcw-mcwstairs-1.0.2-mc1.21.1neoforge.jar` | Client & Server | Tetap | `177fe382ff22caa14983d862ead2717321315a5e4afa778d245e9acd2f61608d` |
| 40 | `mcw-mcwwindows-2.4.2-mc1.21.1neoforge.jar` | Client & Server | Tetap | `8970c40ec622edd34c9b055226b403af08ab441c77303a6dc625ae18005f8184` |
| 41 | `mcw-roofs-2.3.2-mc1.21.1neoforge.jar` | Client & Server | Tetap | `25c79def993a24b05b0f8494ee9417717d469bc000d5ed7c219b47dcc3b3e9c8` |
| 42 | `mcw-trapdoors-1.1.5-mc1.21.1neoforge.jar` | Client & Server | Tetap | `1408d46bc2e7515b25b4da8393f8dbb3d79bcd9fb6d51fcf26fe84734c2597af` |
| 43 | `p1nero_bow-neoforge1.21.1-21.16.1.0-neoforge.jar` | Client & Server | Tetap | `152381e53a7be7eb9f09270c9985416eeea17014ec9a3ebdd4f1e8d66e9e7bf4` |
| 44 | `SL-Library-PRE-2.0-1.21.1-NeoForge.jar` | Client & Server | Tetap | `b77428f3487b12b5e57cacb78a4b5e417f3a28c2efab51194151c170f93499e2` |
| 45 | `SLM-EpicFight-1.4.1-1.21.1-NeoForge.jar` | Client & Server | Tetap | `b52d0a0e468e954cdd0bf1796723fbf9172f667c3aba261d6ebf03c23b0ea2cc` |
| 46 | `SLM-Shaders-3.0.1-1.21.1+[NeoForge]-api.jar` | Client & Server (perlu dicek) | Tetap | `12c39506edd080a1477c7e23f8a8403ccc60d2ed1abd2459396e0b8eceede262` |
| 47 | `The-Seven-Deadly-Sins-1.21.1-0.34.7-sprint34h-grimoire.jar` | Client & Server | Update | `d40f5e1a2d1a247e0f32b1322c68c62800d4c7c29430fabf10b375063b4d4304` |

### 2b. Client Only (0 JAR)

| Nama File | Kategori | Status |
| :--- | :--- | :--- |
| (tidak ada) | Client Only | - |

### 2c. Server Only (0 JAR)

| Nama File | Kategori | Status |
| :--- | :--- | :--- |
| (tidak ada di patch ini) | Server Only | - |

### Klasifikasi yang perlu dicek

Ketiganya diletakkan di Client & Server (pilihan aman). Klasifikasi berdasarkan metadata dan isi JAR, belum diuji di dedicated server.

| File | Alasan ragu |
| :--- | :--- |
| `impactful*` | Efek benturan, tapi punya paket jaringan |
| `kaleidoscope_ImmersiveEating*` | Mixin hanya client, tapi punya registry dan paket jaringan |
| `SLM-Shaders*` | Nama berbau shader, tapi dependensi wajib EF-ExtendedDatapacks |

## 3. Daftar Mod Lama/Dibuang yang Wajib Dihapus

| Mod ID | File yang diketahui |
| :--- | :--- |
| `zylob` | `zylob-21.16.2.jar` (semua `zylob*.jar`, client dan server) |
| `twilightforest` | `twilightforest-1.21.1-4.8.3345-universal.jar` |
| `twilightdelight` | `twilightdelight-3.2.10.jar` |
| `delightlib` | `delightlib-26.05.18-1.21-neoforge.jar` |
| `moredelight` | `moredelight-26.05.20a-1.21-neoforge.jar` |
| `mcwholidays` | `mcw-holidays-1.1.2-mc1.21.1neoforge.jar` |
| `windy` | `windy-1.1.1+1.21-neoforge.jar` |
| `kaleidoscope_world_liquor` | `kaleidoscope_world_liquor-1.2.0-neoforge-1.21.1-fix.jar` |
| `regions_unexplored` | `regions-unexplored-0.6.3-neoforge-21.1.jar` |
| `mcwregionsunexplored` | `mcwregionsunexplored-neoforge-1.21.1-1.6.jar` |
| `addonslib` | `addonslib-neoforge-1.21.1-1.14.jar` |

Hapus juga semua `The-Seven-Deadly-Sins-*.jar` selain `The-Seven-Deadly-Sins-1.21.1-0.34.7-sprint34h-grimoire.jar`. Jangan buka world yang berisi blok atau dimensi dari mod di atas tanpa backup: isinya akan hilang.

## 4. Untuk Host (Exaroton)

1. Backup world.
2. Pasang semua JAR dari `1_Client_And_Server/` dan `3_Server_Only/`. Jangan pasang isi `2_Client_Only/`, pastikan NeoForge server `21.1.268`, dan hapus `zylob*.jar` dari server.
3. Keluarkan JAR SDS lama dan mod di bagian 3.
4. Mod server-only yang sudah ada di server (lihat `SERVER_SETUP_MODS.md`: ServerCore, Spark, Chunky, dan lainnya) **jangan dihapus** hanya karena tidak ada di daftar ini. JAR-nya tidak ada di instance sumber, jadi tidak ikut dipaketkan.
5. Restart dan cek `logs/latest.log`. Susunan mod 0.34.7 ini belum diuji di Exaroton.

Gagal masuk server ("mod mismatch"): cocokkan nama file dan SHA-256. Masih crash: kirim `logs/latest.log` ke host.
