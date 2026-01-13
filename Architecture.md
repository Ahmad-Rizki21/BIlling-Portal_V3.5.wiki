# Arsitektur Sistem

Dokumen ini menjelaskan desain teknis dan alur data dari sistem Billing Portal FTTH V3.5.

## High-Level Overview

Sistem ini menggunakan arsitektur **Client-Server** modern dengan komunikasi via RESTful API.

```mermaid
graph TD
    Client[Browser / Mobile App] -->|HTTPS| Nginx[Nginx Web Server]
    
    subgraph Frontend_App
        Nginx -->|Serve Static| Vue[Vue.js Frontend]
    end
    
    subgraph Backend_Services
        Nginx -->|Proxy /api| FastAPI[FastAPI Backend]
        
        FastAPI -->|Query| DB[(PostgreSQL)]
        FastAPI -->|Task Queue| Scheduler[APScheduler]
        FastAPI -->|Cache| Redis[(Redis)]
    end
    
    subgraph External_Services
        FastAPI -->|Network Control| Mikrotik[Mikrotik Router]
        FastAPI -->|Payment| Xendit[Xendit API]
        FastAPI -->|Notif| WA[WhatsApp Gateway]
    end