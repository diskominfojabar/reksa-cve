# REKSA-CVE

Script Python untuk melakukan scanning vulnerability (CVE) terhadap packages yang terinstall di Linux dan menghasilkan laporan HTML simpel.

## 🚀 Fitur Utama

- ✅ **Multi Package Manager Support**: Mendukung dpkg (Debian/Ubuntu), rpm (RHEL/CentOS/Fedora), pacman (Arch), dan apk (Alpine)
- 🔍 **Comprehensive CVE Scanning**: Menggunakan OSV (Open Source Vulnerabilities) API untuk data CVE terkini
- 📊 **Security Scoring**: Sistem scoring otomatis untuk menilai tingkat risiko sistem
- 📈 **HTML Report**: Laporan interaktif dengan fitur search dan filter
- 🎯 **Severity Classification**: Klasifikasi vulnerability berdasarkan tingkat keparahan (Critical, High, Medium, Low)
- 💡 **Remediation Suggestions**: Saran perbaikan untuk setiap vulnerability yang ditemukan

## 📋 Requirements

- Python 3.6+
- Koneksi internet (untuk query CVE database)
- Akses root/sudo (untuk beberapa package manager)

## 🔧 Instalasi

1. Download script:
```bash
wget https://raw.githubusercontent.com/diskominfojabar/reksa-cve/linux_cve_scanner.py
# atau
curl -O https://raw.githubusercontent.com/diskominfojabar/reksa-cve/linux_cve_scanner.py
```

2. Buat executable:
```bash
chmod +x linux_cve_scanner.py
```

3. Install dependencies (jika perlu):
```bash
# Script ini hanya menggunakan Python standard library
# Tidak ada dependencies eksternal yang diperlukan!
```

## 📖 Cara Penggunaan

### Basic Usage

```bash
# Jalankan scan
sudo python3 linux_cve_scanner.py

# atau jika sudah executable
sudo ./linux_cve_scanner.py
```

### Output

Script akan menghasilkan file HTML report dengan nama format:
```
cve_report_YYYYMMDD_HHMMSS.html
```

Report akan berisi:
- **Security Score**: Skor keamanan sistem (0-100)
- **Summary Dashboard**: Total packages, jumlah vulnerability per severity
- **Detailed Table**: Daftar lengkap packages dengan CVE details
- **Remediation Column**: Saran perbaikan untuk setiap vulnerability

## 📊 Interpretasi Security Score

| Score Range | Risk Level | Deskripsi |
|------------|-----------|-----------|
| 80-100 | ✅ LOW RISK | Sistem aman, sedikit atau tidak ada vulnerability |
| 60-79 | ⚠️ MODERATE RISK | Ada beberapa vulnerability, perlu update |
| 40-59 | 🔶 HIGH RISK | Banyak vulnerability, segera lakukan patching |
| 0-39 | 🔴 CRITICAL RISK | Sistem sangat rentan, butuh tindakan segera |

## 🔍 Cara Kerja Script

1. **Package Detection**: Mendeteksi package manager yang digunakan sistem
2. **Package Enumeration**: Mengambil daftar semua packages yang terinstall
3. **CVE Querying**: Query CVE database (OSV API) untuk setiap package
4. **Risk Analysis**: Analisis tingkat risiko berdasarkan severity
5. **Report Generation**: Generate HTML report dengan visualisasi data

## 🛡️ Severity Levels

- **CRITICAL**: Vulnerability kritis yang bisa dieksploitasi remote tanpa autentikasi
- **HIGH**: Vulnerability serius yang memerlukan patching segera
- **MEDIUM**: Vulnerability dengan dampak terbatas atau memerlukan kondisi khusus
- **LOW**: Vulnerability minor dengan dampak minimal

## 📝 Contoh Output

```
======================================================================
🔍 Linux Package CVE Scanner
======================================================================

[1/4] Mendeteksi package manager...
✓ Package manager terdeteksi: dpkg

[2/4] Mengambil daftar packages yang terinstall...
✓ Total packages terdeteksi: 487

[3/4] Melakukan scanning CVE...
⏳ Ini mungkin memakan waktu beberapa menit...
   Progress: 100/487 packages...
   Progress: 200/487 packages...
...
✓ Scanning selesai!
   Packages dengan vulnerability: 23/487

[4/4] Membuat HTML report...
✅ Report berhasil dibuat: cve_report_20241027_143022.html
🔒 Security Score: 78.5/100
⚠️  Total Vulnerabilities: 45

======================================================================
✅ Scanning dan reporting selesai!
======================================================================
```

## ⚙️ Konfigurasi

### Mengubah Limit Scanning

Secara default, script membatasi scanning ke 100 packages untuk demo. Untuk scan lengkap, edit baris berikut di `main()`:

```python
# Hapus atau comment bagian ini untuk scan penuh
if len(packages) > 100:
    packages = packages[:100]
```

### Mengubah CVE Data Source

Script menggunakan OSV API. Anda bisa menambahkan sumber lain dengan mengimplementasi method baru di class `CVEScanner`:

```python
def check_custom_source(self, package_name, version):
    # Implementasi custom source
    pass
```

## 🔐 Security Best Practices

1. **Jalankan Secara Berkala**: Lakukan scanning minimal 1x per minggu
2. **Prioritaskan Critical/High**: Fokus pada vulnerability dengan severity tinggi
3. **Update Sistem**: Selalu update sistem dan packages ke versi terbaru
4. **Monitor CVE Feeds**: Subscribe ke security mailing list distribusi Linux Anda
5. **Backup Sebelum Update**: Selalu backup sebelum melakukan mass update

## 🐛 Troubleshooting

### Error: Package manager tidak terdeteksi
```bash
# Pastikan package manager terinstall
dpkg --version  # Debian/Ubuntu
rpm --version   # RHEL/CentOS
pacman --version # Arch
```

### Error: Permission denied
```bash
# Jalankan dengan sudo
sudo python3 linux_cve_scanner.py
```

### API Rate Limiting
Script sudah include delay (0.6s) antar request. Jika masih terkena rate limit:
- Tingkatkan `self.api_delay` di class `CVEScanner`
- Gunakan API key jika tersedia

## 📚 CVE Data Sources

- **OSV (Open Source Vulnerabilities)**: https://osv.dev
- **NVD (National Vulnerability Database)**: https://nvd.nist.gov
- **Debian Security Tracker**: https://security-tracker.debian.org
- **Red Hat Security Data**: https://access.redhat.com/security

## 🤝 Contributing

Kontribusi sangat diterima! Silakan:
1. Fork repository
2. Buat feature branch
3. Commit changes
4. Push ke branch
5. Buat Pull Request

## 📄 License

MIT License - Silakan gunakan dan modifikasi sesuai kebutuhan.

## ⚠️ Disclaimer

Script ini untuk tujuan audit keamanan dan educational purposes. Hasil scanning bukan jaminan 100% akurat. Selalu verifikasi dengan sumber official dan gunakan tools security lain sebagai second opinion.

## 🔗 Links

- **OSV API Documentation**: https://osv.dev/docs/
- **NVD API Documentation**: https://nvd.nist.gov/developers
- **CVSS Scoring**: https://www.first.org/cvss/

## 📞 Support

Jika menemukan bugs atau memiliki saran, silakan buat issue di repository ini.

---
**Happy Scanning! Stay Secure! 🔒**
