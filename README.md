# Asisten Karier dan Beasiswa
Chatbot RAG berbasis Langflow yang menjawab pertanyaan seputar beasiswa (LPDP, KIP Kuliah) dan persiapan karier (CV, surat lamaran) berdasarkan dokumen resmi.

## Masalah
Informasi beasiswa tersebar di banyak PDF panjang dengan persyaratan berbeda untuk tiap program dan jenjang, sementara persiapan karier sering membingungkan bagi fresh graduate. Project ini membantu pengguna mendapat jawaban spesifik tanpa membaca seluruh dokumen.

## Fitur
- Dua jalur pencarian: beasiswa dan karier (dua collection terpisah di Astra DB)
- Memory percakapan untuk pertanyaan lanjutan
- Menjawab hanya dari dokumen dan menolak pertanyaan di luar topik
- Mengingatkan pengguna mengecek situs resmi untuk jadwal pendaftaran
- Syarat dijelaskan per jenjang atau jalur (misalnya Magister atau Doktor)

## Arsitektur
**Tanya jawab:**
Chat Input → Astra DB (beasiswa dan karier) → Parser → Prompt Template (+ Message History) → Gemini → Chat Output
**Ingest data:**
Read File → Split Text (chunk 400, overlap 50) → Astra DB

## Tools
- Langflow
- Astra DB (Vectorize)
- NVIDIA embedding (`nvidia/nv-embedqa-e5-v5`)
- Google Gemini (Language Model)

## Catatan teknis
Awalnya memakai embedding Gemini, tetapi versi gratisnya dibatasi 30.000 token per menit sehingga PDF besar gagal diproses (error 429). Embedding dipindah ke NVIDIA lewat Astra Vectorize, dan chunk size disesuaikan dengan batas input 512 token.

## Demo
<img width="1005" height="512" alt="Flow 1" src="https://github.com/user-attachments/assets/fa73edf1-28c8-4fad-9458-c12ac2d5c64c" />
<img width="1047" height="680" alt="Flow 2" src="https://github.com/user-attachments/assets/e4f89043-a35e-4669-bd1d-32ad77a32fba" />
<img width="1365" height="767" alt="Playground" src="https://github.com/user-attachments/assets/4425915d-596c-4347-8e2b-c8d26fa49e84" />


![Canvas](screenshots/flow-canvas.png)
![Demo beasiswa](screenshots/demo-beasiswa.png)

## Batasan
- Pertanyaan lanjutan yang sangat singkat kadang menghasilkan pencarian dokumen yang kurang lengkap
- Dokumen karier baru mencakup CV dan surat lamaran
- Flow bergantung pada database pribadi, sehingga perlu mengisi token dan database sendiri untuk menjalankannya

## Cara menjalankan
1. Impor file `Asisten Karier dan Beasiswa.json` ke Langflow
2. Isi token Astra DB dan API key Gemini
3. Buat dua collection di Astra DB (beasiswa dan karier) dengan embedding NVIDIA
4. Unggah dokumen sumber ke collection masing-masing lewat Flow 1

## Sumber data
Dokumen resmi LPDP (lpdp.kemenkeu.go.id), pedoman KIP Kuliah, dan artikel panduan CV serta surat lamaran. Berkas dokumen tidak disertakan di repo ini.

## Catatan
Dikembangkan dari template Onboarding Buddy pada program capstone, dengan modifikasi tema, data, dua jalur retrieval, embedding NVIDIA, memory, dan prompt baru.
