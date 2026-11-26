# MilestonePay-AI — Ollama Recovery & Handover

**Tanggal:** 26 November 2026 (WIB)  
**Status:** proyek ditunda setelah deadline hackathon; jangan hapus atau modifikasi source code.  
**Tujuan:** mencatat perubahan konfigurasi akibat pengerjaan AEGIS dan menyediakan prosedur melanjutkan MilestonePay tanpa mengganggu kedua proyek.

## 1. Identitas proyek

| Item | MilestonePay | AEGIS |
|---|---|---|
| Source code lokal (terakhir diketahui) | `D:\porto\00.paypal hackathon` | `D:\aegis\project` |
| Repo | https://github.com/MENSTRUE/milestonepay-ai | https://github.com/MENSTRUE/AEGIS |
| Penyimpanan model | `F:\MilestonePay-AI\Models` (konfigurasi lama) | `D:\aegis\models\ollama` |
| Endpoint yang direncanakan | `http://127.0.0.1:11434` (cek konfigurasi aplikasi) | `http://127.0.0.1:11435` (isolasi yang disarankan) |

MilestonePay menggunakan React/Vite dan FastAPI berdasarkan catatan pengerjaan sebelumnya. Model aktual MilestonePay belum dipastikan; jangan mengasumsikan Qwen adalah model yang dahulu digunakan.

## 2. Bukti dan kronologi

- Ollama client versi 0.32.5 awalnya gagal terhubung.
- `ollama serve` gagal dengan pesan `Error: mkdir F:\MilestonePay-AI: The system cannot find the path specified.: ensure path elements are traversable`.
- Log menunjukkan `OLLAMA_MODELS=F:\MilestonePay-AI\Models` sebelum perubahan. Output OLD OLLAMA CONFIGURATION menampilkan path itu, tetapi tidak memberi label scope, sehingga scope asal (User atau Machine) tidak bisa dipastikan dari transkrip saja.
- Command AEGIS membuat `D:\aegis\models\ollama` lalu menulis tiga environment variable permanen pada scope User.
- Pada 20:17:56 server AEGIS berhasil listening di 127.0.0.1:11434; CUDA mendeteksi RTX 3050 Ti 4 GiB (sekitar 3.2 GiB tersedia).
- Pada 20:18:46 GET /api/version berhasil HTTP 200. Pada 20:18:48 proses download dimulai. Keberhasilan download dan inferensi akhir belum terbukti dari log yang tersedia.
- User menyatakan menjalankan kedua blok PowerShell termasuk request /api/generate. Tidak ada hasil inferensi yang dilampirkan.
- Tidak ada perintah menghapus, memindahkan, mengedit source MilestonePay, atau menghapus model lama dalam dua blok tersebut. Kondisi fisik file belum diperiksa.

## 3. Perubahan konfigurasi yang dicatat

| Variabel | Sebelum (bukti runtime) | Ditulis permanen ke User |
|---|---|---|
| OLLAMA_MODELS | F:\MilestonePay-AI\Models | D:\aegis\models\ollama |
| OLLAMA_HOST | http://127.0.0.1:11434 | 127.0.0.1:11434 |
| OLLAMA_NO_CLOUD | false (cloud tersedia) | 1 |
| OLLAMA_DEBUG | DEBUG pada sesi diagnosis | tidak ditulis permanen oleh blok tersebut |

Nilai runtime lama HOST dan NO_CLOUD bukan bukti nilai registry lama. Jangan mengklaim bahwa nilai kosong atau nilai tertentu adalah konfigurasi User asli.

### Command permanen yang sudah dijalankan (arsip — jangan jalankan ulang)

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_MODELS", "D:\aegis\models\ollama", "User")
[Environment]::SetEnvironmentVariable("OLLAMA_HOST", "127.0.0.1:11434", "User")
[Environment]::SetEnvironmentVariable("OLLAMA_NO_CLOUD", "1", "User")
```

Command kedua mengatur model storage dan host pada sesi terminal, mengecek /api/version, menarik qwen2.5:1.5b, menjalankan ollama list, POST /api/generate dan ollama ps. Parameter pengujian: temperature=0, num_ctx=2048, num_predict=128, timeout 180 detik. Ini bekerja pada server yang dituju; tidak memindahkan model MilestonePay.

## 4. Audit read-only ketika kembali ke MilestonePay

Jalankan PowerShell berikut. Tidak mengubah file atau konfigurasi.

```powershell
Write-Host "=== OLLAMA ENVIRONMENT ==="
foreach ($name in @("OLLAMA_MODELS","OLLAMA_HOST","OLLAMA_NO_CLOUD","OLLAMA_DEBUG")) {
    [PSCustomObject]@{
        Variable = $name
        Process = [Environment]::GetEnvironmentVariable($name,"Process")
        User = [Environment]::GetEnvironmentVariable($name,"User")
        Machine = [Environment]::GetEnvironmentVariable($name,"Machine")
    }
}
Write-Host "=== PATH CHECK ==="
Test-Path "F:\MilestonePay-AI\Models"
Test-Path "D:\porto\00.paypal hackathon"
Test-Path "D:\aegis\models\ollama"
Get-PSDrive -PSProvider FileSystem
Get-NetTCPConnection -State Listen -LocalPort 11434,11435 -ErrorAction SilentlyContinue |
    Select-Object LocalAddress,LocalPort,OwningProcess
ollama --version
```

Jika drive F: tidak tersedia, sambungkan drive lama atau identifikasi lokasi model dari backup. Jangan membuat folder kosong seolah-olah model lama telah ditemukan. Jika source path berubah, verifikasi lokasi repo yang sebenarnya.

## 5. Menjalankan ulang MilestonePay tanpa mengubah konfigurasi global

Pastikan drive/model lama tersedia dan port 11434 tidak dipakai server AEGIS. Jika server AEGIS masih berjalan di 11434, hentikan secara normal dengan Ctrl+C pada terminal server milik sendiri setelah proses download/inferensi selesai. Jangan menghentikan semua proses Ollama secara paksa.

Terminal 1 (server MilestonePay):

```powershell
$ErrorActionPreference = "Stop"
$oldModels = "F:\MilestonePay-AI\Models"
if (-not (Test-Path -LiteralPath $oldModels -PathType Container)) {
    throw "Lokasi model lama tidak tersedia. Cari drive atau backup asli dahulu."
}
if (Get-NetTCPConnection -LocalPort 11434 -State Listen -ErrorAction SilentlyContinue) {
    throw "Port 11434 sudah dipakai. Identifikasi server sebelum melanjutkan."
}
$env:OLLAMA_MODELS = $oldModels
$env:OLLAMA_HOST = "127.0.0.1:11434"
$env:OLLAMA_NO_CLOUD = "false"
ollama serve
```

NO_CLOUD=false mengikuti perilaku runtime lama yang tercatat; ini bukan izin memakai layanan berbayar. Gunakan model lokal saja. Jika ingin tetap offline/cloud disabled, gunakan 1 pada sesi itu.

Terminal 2:

```powershell
$env:OLLAMA_HOST = "127.0.0.1:11434"
Invoke-RestMethod "http://127.0.0.1:11434/api/version"
Invoke-RestMethod "http://127.0.0.1:11434/api/tags"
ollama list
cd "D:\porto\00.paypal hackathon"
git status
git remote -v
```

Periksa README, .env.example, konfigurasi backend dan nama model aktual secara lokal. Jangan menampilkan secrets atau menimpa .env. Gunakan endpoint dan model yang benar-benar terdaftar.

```powershell
$model = Read-Host "Masukkan nama model MilestonePay dari konfigurasi dan ollama list"
$tags = Invoke-RestMethod "http://127.0.0.1:11434/api/tags"
if ($model -notin $tags.models.name) { throw "Model belum ditemukan pada server lama." }
$body = @{model=$model; prompt="Reply with READY"; stream=$false} | ConvertTo-Json
Invoke-RestMethod -Uri "http://127.0.0.1:11434/api/generate" -Method Post -ContentType "application/json" -Body $body -TimeoutSec 180
ollama ps
```

## 6. AEGIS terisolasi, tanpa perubahan registry

Terminal server AEGIS (setelah memastikan port bebas):

```powershell
New-Item -ItemType Directory -Force -Path "D:\aegis\models\ollama" | Out-Null
$env:OLLAMA_MODELS = "D:\aegis\models\ollama"
$env:OLLAMA_HOST = "127.0.0.1:11435"
$env:OLLAMA_NO_CLOUD = "1"
ollama serve
```

Terminal klien AEGIS:

```powershell
$env:OLLAMA_HOST = "127.0.0.1:11435"
Invoke-RestMethod "http://127.0.0.1:11435/api/version"
ollama list
# Jika model belum tersedia:
ollama pull qwen2.5:1.5b
```

Atur URL backend AEGIS melalui konfigurasi lokal proyek sesuai nama variabel yang digunakan kode. Jangan commit model weights. Kedua server berbagi GPU/RAM sehingga sebaiknya jalankan inference satu per satu pada RTX 3050 Ti 4 GB. Perubahan port AEGIS adalah rekomendasi, belum terverifikasi pada backend.

## 7. Pemulihan konfigurasi permanen (opsional, jangan otomatis)

Konfigurasi permanen telah berubah, tetapi pemulihan persis tidak dapat dijamin karena snapshot scope sebelumnya tidak lengkap. Gunakan audit bagian 4. Jika masih ada terminal yang sudah terbuka sebelum perubahan, periksa nilai Process-nya sebagai petunjuk tambahan; itu tetap bukan bukti scope asal.

Sebelum mengubah konfigurasi User, simpan snapshot read-only ke file baru:

```powershell
$p = Join-Path $env:USERPROFILE ("ollama-env-backup-" + (Get-Date -Format "yyyyMMdd-HHmmss") + ".json")
$backup = foreach ($n in @("OLLAMA_MODELS","OLLAMA_HOST","OLLAMA_NO_CLOUD")) {
    [PSCustomObject]@{Name=$n; User=[Environment]::GetEnvironmentVariable($n,"User"); Machine=[Environment]::GetEnvironmentVariable($n,"Machine")}
}
$backup | ConvertTo-Json -Depth 3 | Set-Content -LiteralPath $p -Encoding UTF8
Write-Host $p
```

Jika bukti tambahan memastikan path lama memang scope User, dan drive sudah tersedia, pemilik dapat memilih mengembalikan nilai User OLLAMA_MODELS ke F:\MilestonePay-AI\Models. Jika bukti memastikan path lama hanya scope Machine, hapus hanya override User OLLAMA_MODELS untuk mewarisi Machine. Jangan mengubah Machine. HOST dan NO_CLOUD hanya dikembalikan berdasarkan nilai User asli yang terverifikasi. Tanpa bukti, gunakan override sesi bagian 5 dan 6; jangan menebak atau mereset seluruh konfigurasi. Restart terminal/server terkait setelah perubahan yang disetujui.

## 8. Aturan untuk Kiro/Codex ketika melanjutkan

- Jangan akses/modifikasi AEGIS saat bekerja pada MilestonePay, dan sebaliknya.
- Jangan gunakan SetEnvironmentVariable dengan scope User atau Machine, setx, registry edit, atau uninstall Ollama tanpa persetujuan eksplisit.
- Jangan hapus model, cache, database, source, atau repo lama.
- Audit repo, konfigurasi lokal, model aktual, service health dan test dahulu.
- Jangan menyimpulkan sistem siap hanya karena API version HTTP 200; verifikasi inference nyata lalu integration tests.
- Gunakan solusi lokal gratis. Jangan push tanpa persetujuan pemilik.

## 9. Checklist lanjutan

- [x] Penyebab awal Ollama diketahui: path lama tidak dapat diakses.
- [x] Dampak perubahan User environment terdokumentasi.
- [x] Server AEGIS pernah berhasil listening dan menunjukkan GPU CUDA.
- [ ] Periksa drive F: dan keberadaan model MilestonePay.
- [ ] Identifikasi model asli dan konfigurasi backend MilestonePay.
- [ ] Tentukan apakah perlu pemulihan permanen dengan bukti yang cukup.
- [ ] Uji inference MilestonePay dan health backend.
- [ ] Validasi AEGIS pada port terpisah jika digunakan bersamaan.

Referensi konfigurasi Ollama: https://github.com/ollama/ollama/blob/main/docs/faq.mdx

Catatan ini dibuat dari log dan command user, bukan inspeksi langsung laptop. Simpan di folder dokumen pribadi atau root MilestonePay secara manual bila diinginkan. Tidak ada perubahan yang diterapkan pada kedua proyek oleh pembuatan dokumen ini.
