# Garuda Logistics VTC Desktop Tracker Releases

Repositori ini menyediakan berkas distribusi resmi untuk aplikasi desktop **Garuda Logistics VTC Tracker** (Euro Truck Simulator 2 & American Truck Simulator).

## Berkas Rilis

Setiap rilis di [Releases](https://github.com/AgungPramono/vtc-tracker-releases/releases/latest) memuat:

- Installer Windows `.exe` (NSIS) dan `.msi` (WiX)
- Plugin telemetri native `garuda_telemetry.dll` (SCS Telemetry SDK 1.17 ABI, ikut terpaket di installer maupun tersedia terpisah)
- `SHA256SUMS.txt` untuk verifikasi integritas berkas

## Verifikasi Checksum di Windows

Jalankan perintah berikut di Command Prompt atau PowerShell sebelum menjalankan installer:

```cmd
certutil -hashfile <nama-berkas> SHA256
```

Bandingkan hasilnya dengan baris yang sesuai di `SHA256SUMS.txt`.

## Kode Sumber & Portal Web

Kode sumber aplikasi desktop dikelola terpisah pada repositori privat. Informasi keanggotaan dan logbook tersedia melalui portal web Garuda Logistics VTC (`/download-tracker`).
