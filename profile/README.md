# 🚀 Telkomsel AI Workflow Automation

Repository ini berisi proyek pengembangan sistem **Workflow Automation** menggunakan [n8n](https://n8n.io), [Flutter](https://flutter.dev), dan [Qdrant Vector Store](https://qdrant.tech) untuk mendukung integrasi chatbot berbasis AI.

## 📌 Deskripsi
Proyek ini bertujuan untuk membangun arsitektur otomatisasi alur kerja yang dapat menghubungkan aplikasi mobile dengan sistem backend yang mampu melakukan:
- Penyimpanan dan pencarian dokumen berbasis **semantic search** menggunakan *vector embeddings*.
- *Rule-Based Routing* untuk memisahkan jalur eksekusi sesuai kategori permintaan pengguna.
- Integrasi real-time antara aplikasi mobile dan backend melalui API.

## 🏗️ Arsitektur Sistem
- **Flutter App** → Antarmuka pengguna untuk mengirim pertanyaan dan menampilkan hasil.
- **n8n Workflow** → Mengatur alur proses, *rule-based routing*, dan integrasi API.
- **Qdrant Vector Store** → Menyimpan embedding dan melakukan pencarian dokumen berbasis vektor.

## 📂 Struktur Repository
- **backend-express** Source code backend.
- **mobile-tsel-ai-lab** Source code aplikasi mobile.
- **n8n_workflows** Konfigurasi workflow n8n.
- **.github** Dokumentasi utama

## ⚙️ Fitur Utama
- **Rule-Based Routing** dengan *Switch node* di n8n.
- **Integrasi Qdrant** untuk pencarian berbasis makna.
- API terhubung langsung antara Flutter dan n8n.
- Mendukung *semantic search* dengan *vector embeddings*.

## 🚀 Cara Menjalankan
### 1. Jalankan docker compose
```bash
docker compose up -d
```
### 2. Jalankan backend
```bash
cd backend-express
npm run start
```
### 3. Jalankan flutter
```bash
cd mobile-tsel-ai-lab
flutter pub get
flutter run
```

## 👥 Kontributor

Terima kasih kepada semua anggota tim yang telah berkontribusi dalam pengembangan proyek ini:

| Nama | Peran |
|------|-------|
| **Pramana Putra** | Team Lead Project  |
| **M. Rafif A. Purnomo** | membuat workflow automation di n8n  |
| **M. Thariq Akmal** | membuat dan mengintegrasikan workflow automation di flutter | 
| **Arya Wibawa** | membuat workflow automation di dify | 