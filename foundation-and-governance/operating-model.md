---
description: Setiap lead dapat membentuk timnya dalam mandat yang disepakati.
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# 👏 CLAPS Operating Model

**ID:** CLAPS-OM-001 · v0.1 · 9 Desember 2026 · Untuk ratifikasi

## 1. Mandat dan akuntabilitas

| Domain | Lead / PIC | Mitra kerja | Hak keputusan |
| --- | --- | --- | --- |
| Product, roadmap, architecture, AI | v11.47 | Vanny, Barkah, Pumpung/Hendra | Scope dalam canon; lintas domain dibahas bersama |
| Filosofi, program, konten, kualitas | Vanny | v11.47, editor/peninjau, Barkah | Kelayakan metodologi dan konten; izin kreator terpisah |
| Business, partnership, creative economy | Pumpung & Hendra, setara | v11.47, Vanny | Strategi disetujui; satu PIC per peluang |
| Funding | Pumpung & Hendra bersama | v11.47 (produk/anggaran), Vanny (impact), Barkah (demo) | Tidak mengikat pendanaan tanpa otorisasi |
| Engineering | Barkah, langsung di bawah v11.47 | Tim teknis yang ditunjuk | Memilih cara teknis dalam scope; eskalasi perubahan material |
| AI-assisted orchestration | v11.47 dengan dukungan AI | Seluruh PIC | AI menyiapkan analisis; manusia mengotorisasi |

Setiap lead dapat membentuk timnya dalam mandat yang disepakati. Pembagian Pumpung/Hendra tidak diasumsikan dari kompetensi atau relasi yang belum diketahui; bagi berdasarkan peluang aktual. Jabatan legal, struktur saham, gaji, kontrak dan hak tanda tangan belum ditetapkan. Barkah menjalankan mandat teknologi sebagai bagian dari Prof. NOTA; akses inti v11.47/Barkah dibatasi pada keduanya, SDM selanjutnya role-based. Peran infrastruktur berbeda dari peran aplikasi Studio editor/reviewer.

## 2. Decision rights (usulan ratifikasi)

- Operasional rutin dalam scope: PIC domain memutuskan dan mencatat hasil.
- Lintas domain/strategi, perubahan canon, bisnis, IP, perlindungan anak/data: Core Leadership menyelaraskan bersama; pemilik hak dan otoritas terkait menyetujui.
- Pengeluaran, kontrak, komitmen pendanaan, production release, publikasi repo: persetujuan eksplisit v11.47 dan/atau pihak berwenang secara legal; izin kreator/pihak ketiga tetap diperlukan.
- Insiden keamanan: hentikan risiko, eskalasi segera ke v11.47/Barkah, catat tindakan. Jangan menunggu rapat rutin.
- Jika belum sepakat: catat opsi, alasan, PIC mencari bukti, deadline keputusan. Diam bukan persetujuan. Aturan voting belum ditetapkan; sepakati malam ini bila diperlukan.

## 3. Siklus SIT–TALK–ACTION–REPEAT

| Langkah | Input | Output | Penanggung jawab |
| --- | --- | --- | --- |
| Sit/Talk | Feedback WhatsApp, evidence, kebutuhan | Opsi dan rekomendasi | v11.47 + AI / lead domain |
| Decide | Opsi, risiko, batas | ID keputusan, status, approver | Pemilik mandat / Core Leadership |
| Record | Keputusan aktual | Canon/Decision Register, versi | v11.47 / PIC dokumentasi |
| Sync | Link dokumen berlaku | Tim paham perubahan dan dampak | v11.47 |
| Action | Work Brief disetujui | Ticket / artefak / milestone | PIC |
| Review | Evidence, demo, laporan | Accept/revise/blocked | Reviewer dalam brief |
| Repeat | Feedback dan hasil | Keputusan baru jika perlu | Semua sesuai mandat |

Status keputusan: DRAFT, PROPOSED, APPROVED, FROZEN, SUPERSEDED. Status pekerjaan: PENDING, IN EXECUTION, BLOCKED, IMPLEMENTED, ACCEPTED. Jangan mencampur keduanya. FROZEN hanya berubah melalui record baru; issue closed bukan otomatis release approved.

## 4. Dokumentasi dan sistem kebenaran

| Tempat | Fungsi | Batas |
| --- | --- | --- |
| Chat v11.47 + AI | Riset, orkestrasi, audit, penyusunan keputusan | Bukan satu-satunya penyimpan keputusan |
| WhatsApp grup CLAPS | Diskusi leadership, feedback dan sync | Keputusan material dipindah ke canonical record |
| WhatsApp Barkah | Koordinasi teknis | Tidak mengganti issue dan release evidence |
| GitHub–GitBook `baca.endhonesa.com` | Canon, keputusan, tracker, brief, sync report, feedback | Audience sesuai izin; publikasi hanya versi yang diizinkan |
| Google Drive CLAPS | Arsip PDF, HTML, artwork, desain, rekaman dan bukti | Link dari record; akses, lisensi dan provenance tercatat |
| GitHub aplikasi | Source, migrations, issues, PR, CI, technical ADR | Tidak menaruh dokumen rahasia/artefak tak berizin di repo publik |
| Vercel | Deployment dan evidence runtime | Preview ≠ Production |
| Supabase | Backend, katalog, Studio auth, database | Data keluarga lokal dalam MVP; lingkungan nyata bukan eksperimen bebas |
| AI gateway/third parties | Layanan jika dibutuhkan | Evaluasi data, budget, akses dan exit plan dahulu |

ID: CLAPS-MC, OM, DR, MT, F0, WB, SR, FR, FUND, MEET. Gunakan versi, tanggal WIB, status, PIC, approver dan referensi. File stabil terpisah dari log yang berubah. Link artefak Drive dengan ID/version/checksum bila relevan. Jangan menduplikasi sumber kebenaran; record keputusan menentukan arah, repo aplikasi menentukan implementasi aktual.

## 5. Ritme koordinasi (usulan)

Setiap PIC memberi update singkat saat milestone atau blocker: selesai + bukti, next, blocker, kebutuhan keputusan. Sinkronisasi kelompok berkala sesuai jadwal yang disepakati (usulan mingguan); eskalasi material segera. v11.47 menerbitkan Sync Report setelah keputusan. Meeting berikutnya dimulai dari tracker terakhir, bukan mengulang visi. Ide baru masuk Feedback Register/backlog; tidak menyela epic kecuali risiko kritis atau change request disetujui. Gunakan ID teknis Barkah yang sudah ada (`A2`, `B2`, `C3`, `D4`, `E4`, `R6`, dst); ID strategis merujuk issue teknis.

## 6. Handoff dan acceptance

Work Brief memiliki tujuan, out-of-scope, PIC, reviewer, target, budget, dependency, bukti dan acceptance. PIC menerima atau mengajukan estimasi/batas. Reviewer memeriksa bukti pada commit/deployment/version tepat, bukan sekadar chat “done”. Jika belum lulus, buat tindakan terukur. Tidak ada release atau expenditure tanpa izin. Lihat [Execution Templates](../project-management/execution-templates.md).


***

P.S. Read this document freely for information and guidance. Do not redistribute or restate—no quotes, summaries, paraphrases, or derivatives—without prior written permission from [**Prof. NOTA**](https://nota.endhonesa.com/). Sharing the link is allowed. So, share the link, not the text. Do not discuss or re-tell the contents in any form—written, spoken, or recorded—without prior written permission.

***
