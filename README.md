# Buku Besar Anti-Curang untuk Kompetisi Data Science
UAS Keamanan dan Integritas Data, Semester Gasal 2026/2027

Sistem log-audit kriptografi untuk panitia kompetisi data science. Panitia dituduh curang itu masalah nyata: skor diubah, submission pesaing "hilang", kunci jawaban diganti belakangan. Log ini membuat semua itu **terdeteksi dan bisa dibuktikan ke pihak ketiga**.

```bash
pip install cryptography argon2-cffi matplotlib
python auditlog.py all            # selftest + demo + 9 serangan + ratchet + benchmark -> ./out
python auditlog.py all --quick    # versi cepat (~5 dtk)
python auditlog.py verify out/ledger_full.jsonl --pub <public key bendahara>
```

## 1. Apa yang beda dari solusi umum
Solusi umum: hash chain + HMAC + satu root Merkle yang ditandatangani, lalu 7 serangan lulus semua. Kami lulus 7 itu, lalu **menyerang batas rancangan sendiri**:

| Lubang yang kami temukan pada rancangan standar | Penutup (tambahan kami) | Bukti di matriks |
|---|---|---|
| Satu kunci HMAC bocor = **seluruh** riwayat bisa dipalsukan | **Key ratchet**: K(e+1)=SHA256(K(e)), kunci lama dihapus | Eksperimen ratchet: 100% -> 0% entri bisa dipalsukan |
| Pemegang private key + kunci HMAC bisa menulis ulang sejarah dan menandatangani ulang, **lolos** dari spek dasar | **Witness co-signing 2-dari-3** + **consistency proof** (RFC 6962/9162) | Serangan 8: varian C lolos, D/E tertangkap |
| Buang ekor log **beserta checkpoint penutupnya** menghasilkan prefiks yang valid | Witness menyimpan "head" terakhir; verifikator membandingkan | Serangan 9: C lolos, D/E tertangkap |
| Panitia bisa mengganti kunci jawaban setelah lomba | **Commit-reveal**: hash(salt + hash(labels)) dicatat di baris 0 | `demo` |

Keputusan desain yang perlu bisa kalian bela:
- Daun Merkle = `H(0x00 || hash_entri || tag_hmac)`. Jadi tanda tangan root juga mengikat tag HMAC.
- Checkpoint tiap 1.000 entri **dan** satu checkpoint penutup di akhir bulan. Root-nya kumulatif (bukan pohon terpisah per batch) supaya consistency proof mungkin. Kalau dosen membaca "per batch" secara harfiah, jelaskan bahwa tiap batch adalah subpohon dari pohon kumulatif dan checkpoint-nya ditandatangani per batch.
- Domain separation (`E1|`, `CP1|`, `WIT1|`, `0x00/0x01`) supaya satu tanda tangan/hash tidak bisa dipakai ulang di konteks lain.

## 2. Pemetaan ke spesifikasi panduan (centang sebelum kumpul)
| Spesifikasi | Lokasi di `auditlog.py` |
|---|---|
| Modul pencatat: timestamp, id, data, prev_hash, hmac | `Treasurer.append` |
| Merkle per batch + root ditandatangani bersama jumlah entri dan waktu | `Treasurer._checkpoint` (field `size`, `ts`, `root`, `sig`) |
| Verifikator hanya pegang public key; keluaran valid/tidak + nomor baris | `verify(..., checks={"chain","sig"})`, CLI `verify` |
| Data sintetis >= 1.000 baris, skrip sendiri | `make_events` (default 2.500 baris) |
| Serangan 1-7 | `atk1`..`atk7`, matriks di `out/matriks_serangan.md` |
| Q1 kenapa hash chain kalah di serangan 5 | baris 5 kolom A vs B/C |
| Q2 siapa bisa verifikasi HMAC vs tanda tangan | kolom B (butuh kunci rahasia) vs C (cukup public key) |
| Q3 simpan/rotasi/cabut kunci | `protect_bytes` (Argon2id + ChaCha20-Poly1305), `rotation_record`, `revocation_record`, `KeyDirectory`, `keys_demo`; ratchet HMAC di `Treasurer._checkpoint`. Anggota 3 menuliskan kebijakannya di laporan |

## 3. Pembagian tugas (3 orang)

| | Porsi | Peran |
|---|---|---|
| **Anggota 1 (ketua)** | ~55-60% | Arsitek kriptografi dan integrator |
| **Anggota 2** | ~20% | Penguji serangan dan eksperimen |
| **Anggota 3** | ~20% | Laporan, kebijakan kunci, demo |

### Anggota 1: bagian tersulit
- Inti kripto: Merkle RFC 6962 (inklusi + konsistensi), `Frontier`, ratchet, witness, `verify()`.
- Serangan 5, 6, 8, 9 (yang butuh `rebuild`) dan eksperimen ratchet.
- Review semua PR anggota lain, rilis akhir, merge ke `main`.
- Menjawab pertanyaan teknis dosen saat demo (bagian 3-6 skrip demo).
- Deliverable tertulis: Bab "Desain dan Analisis Keamanan" laporan (threat model teknis + argumen kenapa tiap lapis perlu).

### Anggota 2: eksperimen dan kualitas
- Menjalankan ulang semua dan **mencoba menjebol**: tambah minimal 3 serangan baru (mis. mengubah field `ep`, memakai ulang tanda tangan checkpoint lama, hapus checkpoint tengah) dan masukkan ke `ATTACKS`.
- Tulis `tests/test_auditlog.py` (pytest): tiap serangan terdeteksi, log asli valid, Merkle properti.
- Perbesar eksperimen: `--trials 100`, variasi `batch` (250/500/1000/2000) dan ukur trade-off jendela ekor tak tersegel vs overhead.
- Rapikan grafik laporan (ratchet.png, kurva benchmark), GitHub Actions untuk `selftest`.
- Deliverable tertulis: Bab "Evaluasi Kuantitatif".

### Anggota 3: laporan dan demo
- Threat model: aset, aktor (anggota panitia nakal, peretas server, panitia + saksi berkolusi), kemampuan, batas kepercayaan.
- Jawab Q1-Q3 di laporan. Untuk Q3 tulis kebijakannya berdasarkan modul manajemen kunci yang sudah ada (`python auditlog.py keys`): penyimpanan terenkripsi Argon2id, rotasi terencana ditandatangani kunci lama, pencabutan darurat ditandatangani kunci root offline. Tambahkan prosedur operasional (siapa memegang kunci root, di mana disimpan, siapa boleh memicu pencabutan) dan analisis risikonya.
- Susun laporan <= 15 halaman, README, slide, dan latih demo 10 menit.
- Deliverable tertulis: Bab Pendahuluan, Threat Model, Kebijakan Kunci, Kesimpulan dan Batasan.

Catatan bobot: kontribusi terlihat dari commit di GitHub. Pastikan tiap orang commit bagiannya sendiri dengan pesan commit jelas, karena itu yang biasanya dilihat saat penilaian kelompok.

## 4. Kerangka laporan (15 halaman)
1. Pendahuluan dan studi kasus (1 hlm)
2. Threat model dan 9 skenario (2 hlm)
3. Desain: lapisan L1-L7, kenapa tiap lapis ada (3 hlm)
4. Implementasi dan keputusan desain (2 hlm)
5. Evaluasi kuantitatif: matriks 9x5, ratchet, benchmark (3 hlm)
6. Jawaban Q1-Q3 (2 hlm)
7. Batasan dan rekomendasi mitigasi (1 hlm)
8. Kesimpulan, referensi (1 hlm)

## 5. Skrip demo 10 menit
1. (1 mnt) Cerita: "panitia dituduh curang". Tunjukkan `ledger_full.jsonl`.
2. (1 mnt) `python auditlog.py demo`: log valid; auditor eksternal hanya pakai public key.
3. (2 mnt) Serangan 1-4 pada hash chain: lokasi baris tepat.
4. (2 mnt) Serangan 5: kolom A lolos, B/C tertangkap. "Hash saja tidak cukup."
5. (2 mnt) Serangan 6 dan 8: tanda tangan menolong, lalu tanda tangan pun bisa dicuri. Tunjukkan saksi MENOLAK.
6. (1 mnt) Ratchet: 100% -> 0%. Bukti per-baris 352 byte vs unduh 2.000 baris.
7. (1 mnt) Batasan dan penutup.

## 6. Batasan yang jujur (taruh di laporan)
- **Ekor tak tersegel**: entri sejak checkpoint terakhir belum dilindungi tanda tangan; jendela maksimal `batch-1` entri. Mitigasi: checkpoint juga berbasis waktu, batch lebih kecil.
- **Saksi harus benar-benar independen.** Jika 2 dari 3 saksi berkolusi dengan bendahara, serangan 8 lolos. Ini asumsi kepercayaan, bukan bug kode.
- Penghapusan kunci di Python (`bytearray` di-nol-kan) tidak dijamin menghapus semua salinan memori. Produksi: HSM atau enclave.
- Verifikator mengandaikan `heads` saksi diambil lewat kanal terautentikasi.
- Garis waktu/timestamp berasal dari pencatat sendiri; tidak ada sumber waktu tepercaya (bisa ditambah RFC 3161).
- Data uji sintetis; angka benchmark bergantung mesin.

## 7. Referensi (verifikasi sendiri sebelum dikutip)
- RFC 6962 (Certificate Transparency) dan RFC 9162 (CT v2): Merkle tree, inclusion dan consistency proof.
- Schneier dan Kelsey, "Cryptographic Support for Secure Logs on Untrusted Machines" (USENIX Security, 1998): hash chain dengan kunci berevolusi.
- Crosby dan Wallach, "Efficient Data Structures for Tamper-Evident Logging" (USENIX Security, 2009).
- Syta dkk., "Keeping Authorities Honest or Bust with Decentralized Witness Cosigning" (IEEE S&P, 2016).
- RFC 8032: Ed25519.
