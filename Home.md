# Welcome to Billing Jelantik Wiki

**Billing Portal FTTH V3.5** adalah sistem billing komprehensif untuk layanan Fiber to the Home (FTTH) yang dirancang dengan fitur lengkap, performa tinggi, dan skalabilitas yang baik.

## 🚀 Fitur Utama

- **Manajemen Pelanggan**: Pengelolaan data pelanggan, paket langganan, dan status pembayaran secara real-time.
- **Manajemen Layanan**: Konfigurasi paket layanan, harga, dan bandwidth.
- **Invoice & Pembayaran**: 
  - Generate invoice otomatis.
  - Integrasi Payment Gateway (Xendit).
  - Notifikasi via WhatsApp.
- **Inventory Management**: Pelacakan perangkat (ONT/ONU) dan infrastruktur jaringan.
- **Monitoring Dashboard**: Real-time monitoring traffic dan revenue.
- **Mobile Support**: Aplikasi mobile yang terintegrasi (via Capacitor).

## 🛠 Teknologi

Sistem ini dibangun menggunakan tech stack modern yang reliable:

### Backend
- **Framework**: FastAPI (Python)
- **Database**: PostgreSQL
- **ORM**: SQLAlchemy + Alembic Migrations
- **Payment**: Xendit Integration
- **Network**: Mikrotik API Integration

### Frontend
- **Framework**: Vue.js 3
- **UI Lib**: Vuetify (Material Design)
- **State**: Pinia
- **Build Tool**: Vite

### Infrastructure
- **Cache**: Redis
- **Web Server**: Nginx
- **Container**: Docker Support (Optional)

---
*Dokumentasi ini mencakup panduan instalasi, penggunaan, hingga deployment ke production.*