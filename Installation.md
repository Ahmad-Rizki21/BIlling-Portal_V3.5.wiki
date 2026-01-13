# Panduan Instalasi (Local Development)

Ikuti langkah-langkah berikut untuk menjalankan aplikasi di komputer lokal anda.

## Prerequisites
Pastikan anda sudah menginstall:
- Python 3.9+
- Node.js 16+
- PostgreSQL 12+
- Redis (Opsional, disarankan)

## 1. Setup Backend

```bash
# Clone repository
git clone [https://github.com/Ahmad-Rizki21/BIlling-Portal_V3.5.git](https://github.com/Ahmad-Rizki21/BIlling-Portal_V3.5.git)
cd BIlling-Portal_V3.5

# Buat virtual environment
python3 -m venv venv
# Windows: venv\Scripts\activate
# Linux/Mac: source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Setup Environment
cp .env.example .env
# Edit file .env sesuai konfigurasi database lokal anda

# Setup Database & Migrations
alembic upgrade head

# Jalankan Server
uvicorn app.main:app --reload


cd frontend

# Install dependencies
npm install

# Jalankan Development Server
npm run dev


Akses aplikasi di:

Frontend: http://localhost:5173/
Backend API: http://localhost:8000/
Docs: http://localhost:8000/docs
