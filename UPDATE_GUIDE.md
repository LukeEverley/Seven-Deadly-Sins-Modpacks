# Cara Update

Versi terbaru: **Update Patch v10**. Minecraft 1.21.1, NeoForge 21.1.268.
Kamu dan teman-teman harus pakai versi yang sama, kalau tidak, tidak bisa join.

## Cara 1: otomatis (Antigravity)

Tutup Minecraft, lalu tempel ini ke Antigravity:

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
6. Pasang keybind: download https://raw.githubusercontent.com/LukeEverley/Seven-Deadly-Sins-Modpacks/master/options_preset_share.txt, salin <Profile>\options.txt menjadi options.txt.backup_keybind, lalu di <Profile>\options.txt ganti HANYA baris yang diawali "key_" dengan baris bernama sama dari file itu, dan tambahkan baris "key_" yang belum ada. Jangan mengubah baris lain. Jika options.txt belum ada, jalankan game sekali lalu ulangi langkah ini.
```

## Cara 2: manual

1. Download [mod terbaru](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.45.0/The-Seven-Deadly-Sins-1.21.1-0.45.0.jar) dan [paket pendukung](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/v0.45.0/1_Client_And_Server.zip).
2. Buka folder profil (Modrinth: klik profil, titik tiga, **Open folder**).
3. Di `mods`, hapus `The-Seven-Deadly-Sins` yang lama lalu masukkan yang baru. Salin juga mod dari paket pendukung kalau belum punya.
4. Salin folder `config` dari paket pendukung ke profil, pilih timpa.

## Tombol penting

| Aksi | Tombol |
| :--- | :--- |
| Battle Mode | `\` |
| Roda stance dan pilih ultimate | tahan `R` |
| Skill / Ultimate / Sihir | `Z` / `X` / `C` |
| Dodge / Sneak | `Left Alt` / `Tab` |
| Grimoire / Menu | `G` / `K` |
| Tandai tujuan | `N` di peta, `Tab+N` di dunia |

Mau keybind sama persis? Langkah 6 di Cara 1 sudah memasangnya, atau ambil manual dari [sini](https://raw.githubusercontent.com/LukeEverley/Seven-Deadly-Sins-Modpacks/master/options_preset_share.txt).

## Baru pertama kali main?

Minta salinan profil modpack lengkap dari host dulu, baru ikuti langkah di atas.

Isi tiap update ada di halaman [Releases](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases).
