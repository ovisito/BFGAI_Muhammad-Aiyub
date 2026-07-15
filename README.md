# Proyek Akhir: Generative Image Suite (Pipeline Notebook)

## Latar Belakang dan Tujuan
Notebook ini adalah bagian dari submission proyek akhir kelas Generative AI. Tujuan utamanya adalah:
1. Membangun pemahaman teknis tentang Stable Diffusion 1.5.
2. Melakukan eksperimen parameter (Guidance Scale, Inference Steps, Scheduler) untuk mengontrol hasil generasi gambar.
3. Mengimplementasikan Image-to-Image (Inpainting & Outpainting) untuk manipulasi gambar.
4. Menghasilkan gambar yang **semirip mungkin** dengan contoh di soal (Cyberpunk City) melalui rekayasa prompt dan parameter.

## Catatan Penting dari Reviewer (Perbaikan yang Dilakukan)
- **Masalah Sebelumnya**: Gambar yang dihasilkan tidak mendekati contoh karena gaya visual, komposisi, dan detail tidak sesuai.
- **Akar Masalah**: Prompt terlalu pendek (hanya deskripsi subjek) tanpa arahan gaya (medium, artistik, lighting, referensi kualitas).
- **Solusi**:
  - Prompt diperkaya dengan 6 komponen (Subject, Medium, Style, Artist Reference, Lighting/Resolution, Color).
  - Guidance Scale dinaikkan menjadi 8.5 agar prompt panjang diikuti dengan baik.
  - Inference Steps dinaikkan menjadi 40 untuk detail maksimal.
  - Scheduler DPM++ 2M Karras digunakan (Advanced) untuk hasil tajam dan stabil.

**Pastikan menjalankan sel secara berurutan (Runtime -> Run all) di Google Colab dengan GPU T4.**
