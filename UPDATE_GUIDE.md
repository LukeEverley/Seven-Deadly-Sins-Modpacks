# The Seven Deadly Sins: Update Guide (v0.34.9)

**WAJIB: Minecraft 1.21.1 dengan NeoForge `21.1.268`.** Client dan server harus memakai JAR `kitsune_sds` yang sama.

| Item | Nilai |
| :--- | :--- |
| File | `The-Seven-Deadly-Sins-1.21.1-0.34.9-sprint34j-lethal.jar` |
| SHA-256 | `14f8dad00f8fb5a0e5ec6d09edd2b9aa55edbdd33642f56725041936f6d23bed` |
| Ukuran | sekitar 60 MB |

## Bagian A: Patch Cepat (sudah punya modpack v0.34.7)

Direct Download URL:

- https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.34.9/The-Seven-Deadly-Sins-1.21.1-0.34.9-sprint34j-lethal.jar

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
$name = 'The-Seven-Deadly-Sins-1.21.1-0.34.9-sprint34j-lethal.jar'
$url = "https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.34.9/$name"
$hash = '14f8dad00f8fb5a0e5ec6d09edd2b9aa55edbdd33642f56725041936f6d23bed'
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
4. Jalankan **Bagian A** untuk mengganti JAR `kitsune_sds` 0.34.7 dengan 0.34.9.

## Wajib dihapus (client dan server)

`zylob*.jar`, semua `The-Seven-Deadly-Sins-*.jar` selain 0.34.9, dan mod lama: `twilightforest`, `twilightdelight`, `delightlib`, `moredelight`, `mcw-holidays`, `windy`, `kaleidoscope_world_liquor`, `regions-unexplored`, `mcwregionsunexplored`, `addonslib`. Backup world sebelum membuka world yang memuat blok atau dimensi dari mod tersebut.

## Untuk Host (Exaroton)

1. Backup world.
2. Hapus JAR SDS lama, lalu unggah `The-Seven-Deadly-Sins-1.21.1-0.34.9-sprint34j-lethal.jar`.
3. Pastikan NeoForge `21.1.268`, restart, dan cek `logs/latest.log`. Patch ini belum diuji di Exaroton.

## Changelog

- **First-person:** lengan dan senjata di Battle Mode tidak lagi menutupi layar (`[first_person]` di config client).
- **Lethal Combat:** serangan yang tidak di-parry atau di-dodge jauh lebih menghukum; glint menyala tepat di jendela reaksi; glint merah tidak bisa ditangkis. Angka diatur di `sds-server.toml`, bagian `[lethal_combat]`.
- **Epic Fight:** guard dan dodge bawaan membuka perfect parry/dodge, Resolve, Riposte, dan suara SDS.
- **HUD:** hanya elemen milik karakter aktif; HUD Editor memakai HUD asli secara real-time dan elemen tidak bisa keluar layar.
