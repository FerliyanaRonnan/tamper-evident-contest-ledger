# Tamper-Evident Coop Ledger

Log-audit kriptografi untuk koperasi mahasiswa: setiap transaksi simpan-pinjam tercatat dalam log yang **ketahuan jika diubah, dihapus, disisipkan, ditukar urutannya, atau dipotong**, dan dapat diperiksa auditor eksternal hanya dengan *public key*.

Proyek UAS **Keamanan dan Integritas Data**, Semester Gasal 2026/2027, Universitas Negeri Surabaya (UNESA).

**Nama:** Ferliyana Ronnan, Farid Aufa Rafiqi, Rafli Akbar Maulana

---

## Ringkasan

Koperasi mencatat transaksi `SIMPAN`, `TARIK`, `PINJAM`, dan `ANGSUR` dalam file log. Di akhir bulan, auditor eksternal harus yakin log tidak diubah setelah dicatat dan benar-benar diterbitkan bendahara resmi.

Kami membangun sistemnya, **menyerang sistem sendiri dengan 9 skenario**, lalu mengukur hasilnya.

| Lapis | Primitif | Yang dijaga | Asal |
|---|---|---|---|
| L1 | Hash chain SHA-256 | Integritas dan urutan | Spek panduan |
| L2 | HMAC-SHA256 per entri | Autentikasi antar pemegang kunci | Spek panduan |
| L3 | Merkle tree (RFC 6962/9162) | Bukti per baris, lokalisasi | Spek panduan |
| L4 | Tanda tangan Ed25519 per checkpoint | Autentikasi publik, nirsangkal | Spek panduan |
| L5 | Key ratchet HMAC | Kunci bocor tidak bisa memalsukan masa lalu | Tambahan |
| L6 | Consistency proof Merkle | Log baru terbukti perpanjangan log lama | Tambahan |
| L7 | Witness co-signing (2 dari 3 pengurus) | Sejarah tidak bisa ditulis ulang diam-diam | Tambahan |

## Struktur Repositori

```
tamper-evident-coop-ledger/
├── auditlog_koperasi.ipynb   # seluruh kode + dokumentasi, jalankan dari atas ke bawah
├── requirements.txt
├── out/                      # hasil run: log, public key, matriks, grafik, benchmark
├── report/                   # laporan evaluasi keamanan (PDF)
└── README.md
```

## Cara Menjalankan

**Google Colab (disarankan):** unggah `auditlog_koperasi.ipynb`, lalu `Runtime > Run all`. Jika `argon2-cffi` belum ada, jalankan `!pip install -q cryptography argon2-cffi` di sel pertama.

**Lokal (Python 3.10+):**
```bash
git clone https://github.com/<username>/tamper-evident-coop-ledger.git
cd tamper-evident-coop-ledger
pip install -r requirements.txt
jupyter notebook auditlog_koperasi.ipynb
```

Seluruh hasil tersimpan di folder `out/`. Satu kali run penuh memakan waktu sekitar satu menit (benchmark 100.000 entri adalah bagian terlama).

Parameter yang bisa diubah di notebook:

| Parameter | Default | Keterangan |
|---|---|---|
| `N` | 2500 | Jumlah entri log uji (minimal 1.000 sesuai panduan) |
| `BATCH` | 1000 | Ukuran batch per checkpoint |
| `TRIALS` | 100 | Percobaan acak per sel matriks (skenario 7 dan 9 deterministik, jadi 1) |

## Isi Notebook

| Cell | Isi |
|---|---|
| 0-1 | Setup dan primitif (hash, serialisasi kanonik, ratchet) |
| 2 | Merkle tree: akar, bukti inklusi, bukti konsistensi |
| 3 | Bendahara, checkpoint, saksi, data sintetis |
| 4 | Verifikator (hanya butuh public key) |
| 5-6 | Penyerang 9 skenario dan fungsi eksperimen |
| 7 | Manajemen kunci: simpan, rotasi, cabut |
| 8-11 | Demo: alur normal, bukti per baris, penolakan saksi, kunci |
| 12-14 | Hasil: matriks serangan, eksperimen ratchet, benchmark |
| 15-16 | Auditor eksternal memverifikasi file asli dan file yang dirusak |
| 17 | Jawaban pertanyaan analisis, batasan, ringkasan |

## Hasil Utama

### Matriks Serangan (9 skenario x 5 varian)

Varian: **A** hash chain saja, **B** + HMAC, **C** spek dasar (+ Merkle + Ed25519, auditor eksternal), **D** C + saksi, **E** D + HMAC ratchet.

| # | Serangan | A | B | C | D | E |
|---|---|---|---|---|---|---|
| 1 | Ubah nominal satu transaksi | baris | baris | baris | baris | baris |
| 2 | Hapus satu baris | baris | baris | baris | baris | baris |
| 3 | Sisipkan transaksi palsu | baris | baris | baris | baris | baris |
| 4 | Tukar urutan dua baris | baris | baris | baris | baris | baris |
| 5 | Ubah + hitung ulang hash chain | **lolos** | baris | batch | batch | baris |
| 6 | Kunci HMAC bocor | **lolos** | **lolos** | batch | batch | baris |
| 7 | Potong entri terakhir | **lolos** | **lolos** | batch | batch | batch |
| 8 | **[+]** Tulis ulang sejarah + tanda tangan ulang | **lolos** | **lolos** | **lolos** | batch | baris |
| 9 | **[+]** Rollback (buang ekor + checkpoint) | **lolos** | **lolos** | **lolos** | batch | batch |

`baris` = lokasi sampai nomor baris, `batch` = hanya rentang batch, **lolos** = tidak terdeteksi. **[+]** = skenario tambahan di luar panduan.

Dua temuan terpenting: hash chain saja kalah di skenario 5, dan **spek dasar kalah di skenario 8 dan 9** (hanya lapis saksi yang menangkapnya).

### Eksperimen Ratchet

Persentase entri yang bisa dipalsukan penyerang yang kunci HMAC-nya bocor di epoch tertentu (2.500 entri):

| Epoch kunci bocor | Tanpa ratchet | Dengan ratchet |
|---|---|---|
| 0 | 100% | 100% |
| 1 | 100% | 60% |
| 2 | 100% | 20% |
| 3 (kunci berjalan) | 100% | **0%** |

### Bukti Logaritmik

Satu baris dari log 2.500 entri dibuktikan ada di checkpoint hanya dengan **11 hash (352 byte)**, tanpa mengunduh log.

## Pemetaan ke Spesifikasi Panduan

| Spesifikasi | Lokasi |
|---|---|
| Modul pencatat: timestamp, id, data, prev_hash, hmac | `Treasurer.append` (Cell 3) |
| Merkle per batch, root ditandatangani bersama jumlah entri dan waktu | `Treasurer._checkpoint` (Cell 3) |
| Verifikator hanya memegang public key, keluaran valid/tidak valid + nomor baris | `verify` (Cell 4), demo di Cell 15-16 |
| Data sintetis minimal 1.000 baris dari skrip sendiri | `make_events`: 2.500 transaksi (Cell 3) |
| Serangan 1-7 | `atk1`-`atk7` (Cell 5), hasil di Cell 12 |
| Pertanyaan 1: hash chain kalah di skenario 5 | Cell 17 |
| Pertanyaan 2: siapa bisa verifikasi HMAC vs tanda tangan | Cell 17 |
| Pertanyaan 3: simpan, rotasi, cabut kunci | Cell 7 dan Cell 17 |

## Keputusan Desain

- **Daun Merkle = `H(0x00 || hash_entri || tag_hmac)`**: tanda tangan pada akar ikut mengikat tag HMAC.
- **Akar kumulatif** dengan checkpoint tiap 1.000 entri dan satu checkpoint penutup saat tutup buku, agar bukti konsistensi antar-checkpoint dimungkinkan dan ekor log ikut tersegel.
- **Domain separation** (`E1|`, `CP1|`, `WIT1|`, `0x00`/`0x01`) agar hash dan tanda tangan tidak bisa dipakai ulang di konteks lain.
- **Pencabutan kunci ditandatangani kunci root offline**, karena penyerang yang memegang kunci bocor bisa memalsukan catatan rotasi.

## Batasan

- Entri sejak checkpoint terakhir belum dilindungi tanda tangan (maksimal `BATCH - 1` entri). Mitigasi: checkpoint berbasis waktu dan batch lebih kecil.
- Skenario 8 lolos jika 2 dari 3 saksi berkolusi dengan bendahara. Ini asumsi kepercayaan, bukan kelemahan kode.
- Penghapusan kunci di Python tidak menjamin semua salinan memori terhapus. Produksi memerlukan HSM atau enclave.
- Kunci pada simulasi dibangkitkan dari seed agar hasil reprodusibel. **Jangan dipakai di produksi.**
- Waktu berasal dari pencatat sendiri, tanpa sumber waktu tepercaya.
- Kerahasiaan isi log tidak dicakup. Sistem ini menjaga integritas dan autentikasi.

## Anggota dan Kontribusi

| Anggota | Peran | Kontribusi |
|---|---|---|
| Farid Aufa Rafiqi | Arsitek kriptografi dan integrator | Merkle dan bukti konsistensi, ratchet, saksi, verifikator, skenario 5/6/8/9, bab desain di laporan |
| Ferliyana Ronnan | Penguji serangan dan eksperimen | Skenario 1-4/7, uji, perluasan eksperimen, bab evaluasi di laporan |
| Rafli Akbar Maulana | Laporan dan demo | Threat model, kebijakan kunci, laporan, slide, demo |

## Referensi

- RFC 6962 (Certificate Transparency) dan RFC 9162 (Certificate Transparency v2)
- RFC 8032, Edwards-Curve Digital Signature Algorithm (Ed25519)
- B. Schneier dan J. Kelsey, *Cryptographic Support for Secure Logs on Untrusted Machines*, USENIX Security, 1998
- S. Crosby dan D. Wallach, *Efficient Data Structures for Tamper-Evident Logging*, USENIX Security, 2009
- E. Syta dkk., *Keeping Authorities "Honest or Bust" with Decentralized Witness Cosigning*, IEEE S&P, 2016
