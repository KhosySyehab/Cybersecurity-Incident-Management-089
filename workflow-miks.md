# Workflow Implementasi Mini SOC Wazuh di Azure

## 1. Judul Proyek
Implementasi arsitektur Wazuh lengkap di Azure yang terdiri dari:

- 1 Wazuh Manager
- 2 server agent
- Dashboard untuk monitoring dan analisis alert

Proyek ini digunakan sebagai mini SOC untuk kebutuhan tugas kelompok, dengan fokus pada deployment, deteksi anomali, dan pengelolaan logging secara terdistribusi.

## 2. Tujuan
1. Membangun environment Wazuh yang berjalan stabil di Azure student free tier.
2. Menghubungkan dua agent ke Wazuh Manager untuk mengirim log dari server yang berbeda.
3. Menguji kemampuan deteksi Wazuh terhadap traffic tinggi atau pola beban yang tidak normal secara aman dan terkontrol. (Develop a comprehensive Distrubuted Denial of Service (DDoS) attack scenario to test the SIEM's defensive capabilities. This involves creating a Proof of Concept (PoC) demonstrate how Wazuh handles the incident, including its ability to detect anomalous patterns and generate critical alerts).
4. Menata logging density agar data tetap terkirim, tidak terlalu noisy, dan masih mudah dianalisis.

## 3. Ruang Lingkup
Ruang lingkup pekerjaan meliputi:

- Provisioning resource di Azure.
- Install dan konfigurasi Wazuh Manager.
- Install dan enrol dua Wazuh Agent.
- Integrasi dashboard dan indexer.
- Konfigurasi custom rules, decoder, dan alert tuning.
- Skenario pengujian beban terkontrol untuk melihat respons SIEM.
- Dokumentasi hasil dan pembagian tugas tim.

## 4. Arsitektur Target
### Komponen
- **Wazuh Manager**: pusat pengolahan log, decoder, dan rule engine.
- **Agent 1**: server log sumber pertama.
- **Agent 2**: server log sumber kedua.
- **Dashboard/Indexer**: visualisasi dan penyimpanan alert.

### Alur Data
1. Event atau log dibuat di masing-masing server agent.
2. Agent mengirim log ke Wazuh Manager.
3. Manager melakukan decoding dan korelasi rule.
4. Alert dikirim ke indexer.
5. Dashboard menampilkan hasil alert dan statistik.

## 5. Workflow Step by Step dari Awal
### Tahap 1. Persiapan
1. Tentukan pembagian tugas anggota kelompok.
2. Siapkan akun Azure yang aktif dan bisa memakai student free tier.
3. Buat folder dokumentasi proyek agar konfigurasi dan hasil pengujian terdokumentasi.
4. Tentukan nama resource group, virtual network, dan skema penamaan VM.

### Tahap 2. Perencanaan Infrastruktur
1. Pilih region Azure yang dekat dan tersedia untuk free tier.
2. Tentukan spesifikasi VM yang paling hemat resource.
3. Buat topologi jaringan sederhana:
	- 1 subnet untuk manager.
	- 1 subnet untuk agent.
	- 1 public access terbatas untuk SSH atau akses dashboard jika diperlukan.
4. Buat aturan NSG yang ketat agar hanya port yang perlu saja yang dibuka.

### Tahap 3. Provisioning di Azure
1. Buat resource group.
2. Buat virtual network dan subnet.
3. Buat VM untuk Wazuh Manager.
4. Buat 2 VM untuk agent.
5. Tambahkan storage jika perlu untuk log tambahan atau backup.
6. Catat IP address masing-masing server untuk konfigurasi agent enrollment.

### Tahap 4. Instalasi Wazuh Manager
1. Update sistem operasi pada VM manager.
2. Install dependency dasar seperti curl, unzip, dan tools jaringan.
3. Install Wazuh Manager sesuai metode yang dipilih.
4. Aktifkan service yang dibutuhkan.
5. Pastikan dashboard, indexer, dan manager bisa saling terhubung.
6. Verifikasi login dashboard berhasil.

### Tahap 5. Instalasi Wazuh Agent
1. Update sistem operasi pada kedua VM agent.
2. Install Wazuh Agent.
3. Daftarkan agent ke manager.
4. Pastikan agent statusnya aktif dan terhubung.
5. Tambahkan log source yang ingin dipantau, misalnya syslog, auth log, atau web access log.

### Tahap 6. Konfigurasi Rule dan Decoder
1. Tambahkan custom decoder jika ada pola log khusus.
2. Tambahkan custom rules untuk mendeteksi pola anomali.
3. Uji rule dengan log sample sebelum masuk ke produksi lab.
4. Pastikan level alert sudah sesuai, tidak terlalu rendah dan tidak terlalu tinggi.

### Tahap 7. Validasi Awal
1. Kirim log uji dari agent.
2. Cek apakah log muncul di dashboard.
3. Cek apakah rule trigger sesuai ekspektasi.
4. Perbaiki parsing jika ada log yang gagal dibaca.

### Tahap 8. Skenario Pengujian Beban Terkontrol
1. Gunakan metode uji beban yang aman dan terkontrol di environment milik sendiri.
2. Jalankan request dalam jumlah besar namun tetap dalam batas lab.
3. Amati apakah Wazuh menghasilkan alert anomali.
4. Catat response time, jumlah event, dan alert yang muncul.
5. Bandingkan hasil sebelum dan sesudah tuning rule.

Catatan: pengujian ini sebaiknya diposisikan sebagai simulasi beban atau traffic spike yang sah di lab sendiri, bukan serangan nyata.

### Tahap 9. Logging Density dan Distribusi
1. Atur log source yang benar-benar penting saja.
2. Hindari mengirim semua log mentah jika volumenya terlalu besar.
3. Gunakan filtering atau tuning pada agent bila perlu.
4. Pastikan distribusi log dari dua agent seimbang dan mudah dibandingkan.
5. Dokumentasikan perubahan konfigurasi agar mudah direplikasi saat demo.

### Tahap 10. Finalisasi dan Laporan
1. Lakukan test ulang dari awal sampai dashboard.
2. Ambil screenshot bukti deployment dan alert.
3. Tuliskan hasil analisis alert dan tuning.
4. Susun kesimpulan, kendala, dan saran pengembangan.

## 6. Pembagian Jobdesk 3 Anggota
Pembagian kerja dibuat supaya setiap anggota punya area teknis yang jelas, saling terhubung, dan mudah diverifikasi saat demo maupun penilaian laporan.

### Anggota 1 - Infrastruktur, Provisioning, dan Hardening
**Nama**: xxx

Tugas utama:
- Membuat resource group, virtual network, subnet, dan Network Security Group di Azure.
- Menentukan sizing VM yang sesuai student free tier, lalu mendokumentasikan alasan pemilihan CPU, RAM, dan disk.
- Menginstal dan mengonfigurasi Wazuh Manager, indexer, dan dashboard sampai seluruh service healthy.
- Mengatur akses jaringan, termasuk port yang dibuka untuk SSH, dashboard, dan komunikasi agent-manager.
- Melakukan hardening dasar, misalnya pembatasan akses publik, update paket, dan pemeriksaan service setelah reboot.
- Menjadi PIC troubleshooting saat VM gagal boot, service tidak sinkron, atau koneksi antar komponen putus.

Tanggung jawab teknis tambahan:
- Menyusun diagram arsitektur final Azure.
- Menyimpan command provisioning dan konfigurasi inti sebagai bukti reproduksibilitas.
- Mengecek ketersediaan storage, log directory, dan status resource sebelum demo.

Output yang harus dihasilkan:
- Topologi Azure final.
- Daftar IP, port, dan security rule.
- Checklist health service manager, indexer, dan dashboard.

Rencana kerja teknis yang bisa langsung dikerjakan:
1. Buat desain resource Azure terlebih dahulu: resource group, VNet, subnet, dan NSG.
2. Tentukan VM size untuk manager dan 2 agent yang masih aman di student free tier.
3. Provision VM manager lebih dulu, lalu pasang dependency dasar, update OS, dan aktifkan hardening awal.
4. Install stack Wazuh pada manager sampai dashboard, indexer, dan API bisa diakses.
5. Catat seluruh IP dan port yang dipakai, lalu dokumentasikan rule keamanan jaringan.
6. Provision 2 VM agent, install agent package, dan enrol ke manager.
7. Verifikasi status agent di manager dan pastikan keduanya aktif.
8. Cek persistensi log dan health service setelah restart agar deployment siap demo.

Checklist verifikasi minimum:
- `az` resource berhasil dibuat tanpa error.
- SSH ke seluruh VM bisa dilakukan sesuai batasan NSG.
- Wazuh Manager, Indexer, dan Dashboard berstatus sehat.
- Dua agent muncul sebagai active di manager.
- Akses dashboard berhasil dan data log mulai masuk.

Risiko teknis yang harus dijaga:
- Port publik tidak terlalu terbuka.
- Resource VM tidak melebihi limit free tier.
- Service dependency tidak gagal saat boot ulang.
- Credential dan file konfigurasi sensitif tidak ikut tersebar.

### Anggota 2 - Detection Engineering, Decoder, dan Log Analysis
**Nama**: xxx

Tugas utama:
- Menyusun custom decoder untuk format log yang dipantau dari agent.
- Membuat atau menyesuaikan custom rule agar event penting seperti login gagal, traffic spike, atau pola anomali bisa dikenali.
- Menentukan level alert, frequency, dan threshold supaya hasil deteksi tidak terlalu noisy.
- Menganalisis korelasi log dari dua agent untuk melihat perbedaan pola event, intensitas, dan sumber trafik.
- Menguji rule menggunakan log sample dan memastikan parsing, field extraction, serta alert level bekerja sesuai harapan.
- Menyiapkan tuning berulang jika ada false positive atau alert yang terlalu umum.

Tanggung jawab teknis tambahan:
- Menulis referensi rule ID, decoder name, dan log source mapping.
- Menyusun tabel pemetaan antara jenis event dan jenis alert.
- Menjelaskan kenapa suatu event dipilih masuk ke level warning, high, atau critical.

Output yang harus dihasilkan:
- File custom rules dan decoder final.
- Catatan tuning alert dan threshold.
- Hasil analisis log dan bukti alert untuk tiap skenario uji.

### Anggota 3 - Testing, Validasi, Dokumentasi, dan PoC
**Nama**: xxx

Tugas utama:
- Menyusun skenario pengujian beban terkontrol di lab untuk mengamati respons Wazuh terhadap traffic abnormal.
- Menjalankan pengujian pada server agent atau target lab yang sudah disepakati, lalu mencatat waktu, jumlah request, dan respons sistem.
- Mengambil screenshot atau bukti log sebelum, saat, dan sesudah alert muncul.
- Membandingkan hasil pengujian sebelum dan sesudah tuning logging density.
- Menyusun laporan akhir, slide presentasi, dan ringkasan narasi demo.
- Membantu validasi end-to-end dari input log sampai alert muncul di dashboard.

Tanggung jawab teknis tambahan:
- Menyusun tabel skenario uji: input, tujuan, expected alert, dan hasil aktual.
- Memastikan seluruh bukti pengujian tersimpan rapi untuk lampiran laporan.
- Menjadi PIC untuk final rehearsal agar alur demo tidak terputus.

Output yang harus dihasilkan:
- Dokumentasi skenario uji dan hasil observasi.
- Screenshot dashboard, alert, dan timeline pengujian.
- Laporan final dan bahan presentasi.

## 7. Pembagian Output per Anggota
### Anggota 1
- Diagram infrastruktur Azure.
- Konfigurasi VM, network, dan deployment manager.
- Checklist health service.

### Anggota 2
- File custom rules dan decoder.
- Catatan tuning alert.
- Analisis hasil log dan pola anomali.

### Anggota 3
- Hasil pengujian beban terkontrol.
- Screenshot dashboard dan alert.
- Dokumen laporan final dan slide presentasi.

## 8. Deliverables Akhir
1. Arsitektur Wazuh aktif di Azure.
2. Dua agent terhubung ke manager.
3. Dashboard menampilkan alert dengan benar.
4. Custom rule dan decoder bekerja.
5. Laporan workflow lengkap dari awal sampai akhir.
6. Pembagian jobdesk yang jelas untuk 3 anggota kelompok.

## 9. Catatan Penting
- Semua pengujian harus dilakukan di lingkungan yang dikuasai sendiri.
- Gunakan skenario traffic spike yang aman dan terukur untuk kebutuhan demonstrasi.
- Jangan membuka port lebih dari yang diperlukan.
- Simpan semua konfigurasi agar mudah diulang saat presentasi.

## 10. Referensi Dokumen Terkait
- [README.md](Mini-SOC-Implementation/README.md)
- [RUNBOOK.md](Mini-SOC-Implementation/RUNBOOK.md)