# The Seven Deadly Sins: Update Guide (v0.39.0)

**WAJIB: Minecraft 1.21.1 dengan NeoForge `21.1.268`.** Client dan server harus memakai JAR `kitsune_sds` yang sama. Protokol jaringan naik ke `4` (adegan sinematik baru), jadi client lama **tidak bisa join** server 0.39.0.

| Item | Nilai |
| :--- | :--- |
| File | `The-Seven-Deadly-Sins-1.21.1-0.39.0.jar` |
| SHA-256 | `FD61AFD664742E574264CA050F76D09907A5D6DFE8F0050C1B6BEAEDFFF05E69` |
| Ukuran | 62.952.750 byte (sekitar 60 MB) |

> Status: v0.39.0 belum dirilis ke GitHub dan belum diuji penuh di dalam game. URL unduhan di bawah baru aktif setelah release `v0.39.0` dibuat.

## Mod baru di v0.39.0 (client dan server)

Tiga mod ini ditambahkan ke `mods/` (pack sekarang 50 JAR). Salin ke `mods/` bersama JAR SDS; file-nya ada di folder `1_Client_And_Server`.

| Mod | File | Ukuran | SHA-256 |
| :--- | :--- | :--- | :--- |
| Traveler's Lantern | `travelers_lantern-0.4.11-1.21.1-neoforge.jar` | 436.546 byte | `68D16FB0699A746E533FDAD6B1E41A5B0B6822F0C3BB12FDE970EE548F9C93FD` |
| Craftable Saddle | `Craftable Saddle (1.21.1).jar` | 7.406 byte | `AE585B8349B2DECEE255B92435498070401954781305C9AC0BEF7804984A0543` |
| Craftable Horse Armors | `Craftable Horse Armors (1.21.1).jar` | 8.802 byte | `7CAFD92D9F58D0AECBF989119EDA9FCA48684359E79087F674072F1C8C40D436` |

## Bagian A: Patch Cepat (sudah punya modpack v0.34.7)

Direct Download URL (aktif setelah release `v0.39.0` dipublikasikan):

- https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.39.0/The-Seven-Deadly-Sins-1.21.1-0.39.0.jar

Script di bawah hanya mengganti JAR SDS. Setelah itu salin tiga mod baru di atas ke `mods/`, dan salin juga isi `config/` dari `1_Client_And_Server` (Epic Fight, Bountiful, wizard_samurai, dan lainnya diubah di 0.39.0; backup config lama ada di `backup_config_0.38.0/`).

### Instruksi otomatis untuk Antigravity (PC pemain)

**Teman:** berikan file ini ke Antigravity, lalu tulis: "Jalankan Bagian A di file ini."

Antigravity, ikuti berurutan. Ini hanya untuk PC pemain, **bukan** server.

1. Cari folder instance Minecraft 1.21.1 NeoForge yang berisi `mods/` (CurseForge: `%USERPROFILE%\curseforge\minecraft\Instances\*`; Modrinth: `%APPDATA%\ModrinthApp\profiles\*`). Tampilkan path yang ditemukan dan **minta pemilik PC mengonfirmasi** satu path. Jangan menebak.
2. Pastikan Minecraft sudah ditutup. Versi NeoForge instance **harus `21.1.268`**; kalau berbeda, minta pemilik PC menggantinya di launcher sebelum lanjut.
3. Isi `$instance` dengan path itu, lalu jalankan script di bawah apa adanya. Script mengunduh dan memverifikasi dulu; `mods/` baru disentuh setelah hash cocok.
4. JAR SDS lama dan `zylob*.jar` dikeluarkan dari `mods/` ke folder cadangan di luar `mods/`.
5. Jika ada error, **berhenti** dan laporkan pesannya. Jangan mengubah hash, jangan mengunduh dari sumber lain, jangan menjalankan JAR.

```powershell
$instance = "ISI_PATH_INSTANCE"
$ErrorActionPreference = 'Stop'
$ProgressPreference = 'SilentlyContinue'
$name = 'The-Seven-Deadly-Sins-1.21.1-0.39.0.jar'
$url = "https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.39.0/$name"
$hash = 'FD61AFD664742E574264CA050F76D09907A5D6DFE8F0050C1B6BEAEDFFF05E69'
$mods = Join-Path $instance 'mods'
if (-not (Test-Path -LiteralPath $mods)) { throw "Folder mods tidak ditemukan: $mods" }
$tmp = Join-Path $env:TEMP $name
Invoke-WebRequest -UseBasicParsing -Uri $url -OutFile $tmp
if ((Get-FileHash -LiteralPath $tmp).Hash -ne $hash) { throw 'SHA-256 unduhan salah' }
$backup = Join-Path $instance "mods_backup_sds_$(Get-Date -Format yyyyMMdd_HHmmss)"
New-Item -ItemType Directory -Path $backup | Out-Null
Get-ChildItem -LiteralPath $mods -File | Where-Object { $_.Name -like 'The-Seven-Deadly-Sins-*.jar' -or $_.Name -like 'zylob*.jar' } | ForEach-Object { Move-Item -LiteralPath $_.FullName -Destination $backup }
Move-Item -LiteralPath $tmp -Destination (Join-Path $mods $name)
$sds = @(Get-ChildItem -LiteralPath $mods -Filter 'The-Seven-Deadly-Sins-*.jar')
if ($sds.Count -ne 1 -or (Get-FileHash -LiteralPath $sds[0].FullName).Hash -ne $hash) { throw 'Verifikasi akhir gagal' }
if (@(Get-ChildItem -LiteralPath $mods -Filter 'zylob*.jar').Count) { throw 'zylob masih ada di mods' }
"OK: $name terpasang dan SHA-256 cocok. Cadangan: $backup"
```

## Bagian B: Pemain Baru (Full Install)

1. Buat instance Minecraft 1.21.1 dengan NeoForge `21.1.268`.
2. Unduh base modpack dari release `v0.34.7`: https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.34.7/1_Client_And_Server.zip
   SHA-256: `8c296c9c46cd9be934ceb517634134103b988e76afa1b467400fd7fc554d3710`
3. Ekstrak seluruh isinya (47 JAR) ke folder `mods/` yang kosong.
4. Jalankan **Bagian A** untuk mengganti JAR `kitsune_sds` 0.34.7 dengan 0.39.0.
5. Salin tiga mod baru (Traveler's Lantern, Craftable Saddle, Craftable Horse Armors) ke `mods/` dan `config/` dari `1_Client_And_Server`.

## Wajib dihapus (client dan server)

`zylob*.jar`, semua `The-Seven-Deadly-Sins-*.jar` selain 0.39.0, dan mod lama: `twilightforest`, `twilightdelight`, `delightlib`, `moredelight`, `mcw-holidays`, `windy`, `kaleidoscope_world_liquor`, `regions-unexplored`, `mcwregionsunexplored`, `addonslib`. Backup world sebelum membuka world yang memuat blok atau dimensi dari mod tersebut.

## Untuk Host (Exaroton)

1. Backup world.
2. Hapus JAR SDS lama, lalu unggah `The-Seven-Deadly-Sins-1.21.1-0.39.0.jar` dan tiga mod baru.
3. File `serverconfig/kitsune_sds-server.toml` lama tetap dipakai: set `exposedDamageMultiplier` ke `1.40` di sana (atau hapus file-nya agar dibuat ulang). Key `throneDamageCapFraction` dan `generalDamageCapFraction` sudah dihapus; key lama diabaikan.
4. Pastikan NeoForge `21.1.268`, restart, dan cek `logs/latest.log`. Versi ini belum diuji di Exaroton.

## Changelog v0.39.0 (ringkasan 0.35.0 sampai 0.39.0)

- **Kampanye Act I:** 4 bab dan 46 misi, adegan sinematik dalam game (bisa dilewati dengan menahan SPASI), Cursed Totem, wave Night Ambush dari lentera, wave Shrine dari lonceng, dan klimaks tiap bab lewat Guild Steward (sneak + klik kanan). Progres quest, bounty, dan checklist lama direset sekali saat login; Mastery Seal, skill node, guild rank, kamp, dan Act tetap.
- **Stance dan skill:** semua stance, skill kit, ultimate, dan Epic Fight innate terbuka sejak Level 1. Kemajuan Act membuka Mastery Lv.2 (Act II) dan Lv.3 (Act III). Kohaku, Tsukiko, dan Naraku masing-masing punya 4 stance dan Ultimate Energy.
- **Skill Tree Grimoire:** tab SKILLS kini berupa pohon 3 cabang (Blade / Execution, Posture / Guard, Spirit / Support) dengan warna abu (terkunci), emas (bisa dibuka), dan merah tua (dikuasai), plus panel detail dan tombol Unlock. Mata uangnya hanya Mastery Seal, bukan XP.
- **Item dan relic:** drop dikunci ke empat kategori (Mastery Seal, bahan forging, relic aktif, consumable ritual). Delapan relic punya efek langsung: Fang of Wrath +20% posture, Blood Pendant +18% damage pada musuh goyah dan riposte, Purification Bead membersihkan 15 Sin Corruption saat Perfect Parry, Spirit Lantern Orb +20% Resolve dan Ultimate Energy, Iron Parry Bracer -12% damage saat guard, Coin of Greed +25% koin dan peluang Seal pada kill Tier 2+, serta Crown of Pride dan Ring of Lust. 17 relic lain menjadi kenang-kenangan tanpa efek dan tidak lagi jatuh. Shrine Talisman juga menghapus Darkness dan Wither ringan (cooldown 10 detik). Semua item aktif punya tooltip fungsi dan cara pakai.
- **Boss dan Lethal:** boss Sin dipanggil lewat Guild Steward, HP naik per Act, batas damage per Act, fase roar, mix-up Blue ke Red, anti-spam LMB, dan Anti-Vanilla Mode (butuh Battle Mode Epic Fight untuk memukul musuh).
- **Ekonomi dan dunia:** koin Lightman's Currency, kontrak Bountiful, hadiah kill sesuai HP musuh (musuh di bawah 40 HP tidak memberi apa pun), kuil dan persembahan, teh dan feast Hearth Oath, Hirara dan The Oni.
- **Config:** perubahan di `epicfight-common.toml`, `darkdoppelganger-common.toml`, `efprogressivediff-common.toml`, `awakenedmobs-common.toml`, `wizard_samurai`, dan `bountiful.json` (sudah ada di `config/` pada `1_Client_And_Server`).
- **Mod baru:** Traveler's Lantern, Craftable Saddle, Craftable Horse Armors.

## Changelog sebelumnya (v0.34.9)

- **First-person:** lengan dan senjata di Battle Mode tidak lagi menutupi layar (`[first_person]` di config client).
- **Lethal Combat:** serangan yang tidak di-parry atau di-dodge jauh lebih menghukum; glint menyala tepat di jendela reaksi; glint merah tidak bisa ditangkis. Angka diatur di `sds-server.toml`, bagian `[lethal_combat]`.
- **Epic Fight:** guard dan dodge bawaan membuka perfect parry/dodge, Resolve, Riposte, dan suara SDS.
- **HUD:** hanya elemen milik karakter aktif; HUD Editor memakai HUD asli secara real-time dan elemen tidak bisa keluar layar.
