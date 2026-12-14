# 👾 Autonomous Multi-Agent AI Project Manager & Pixel Command Center

Sistem manajemen proyek AI/Data end-to-end yang menggabungkan **orkestrasi 5 agen otonom berbasis LangGraph**, **antarmuka komando Telegram**, **otomasi GitHub Webhook CI/CD**, **persistensi PostgreSQL**, dan **dasbor pemantauan real-time bergaya RPG 16-bit (Pixel Office)**.

## 🏗️ Arsitektur Sistem

[Telegram Bot / GitHub Webhook] ──► [FastAPI + Uvicorn Async Server]
│
▼
[LangGraph Orchestrator]
├── Requirement Agent (Breakdown Tiket DA/DS/AI_ENG)
├── Tracker Agent (Evaluasi Metrik & Quality Gate)
├── Handoff Agent (Transisi Fase & Tiket Estafet)
└── Docs Agent (Model Card, Data Dictionary, GitHub Push)
│
┌───────────────────────┴───────────────────────┐
▼                                               ▼
[PostgreSQL + AsyncPostgresSaver]              [WebSocket /ws/office]
(State, Projects, Tasks, Logs)               (Pixel Office Live Canvas)


## ✨ Fitur Utama
- **5-Agent Hierarchical Workflow:** Delegasi otomatis dari inisiasi spesifikasi, pelacakan eksperimen ML (`ROC-AUC`, `Recall`), validasi *Quality Gate*, hingga estafet fase `DEPLOYMENT`.
- **Pixel Office Live Telemetry:** Visualisasi kanvas HTML5 16-bit dengan animasi status agen (`idle`/`working`), animasi paket estafet antar-meja, serta **Live Project Board** yang tersinkronisasi langsung dengan PostgreSQL.
- **Bidirectional GitHub & Telegram Integration:** Perintah bahasa alami melalui Telegram, laporan *Daily Standup* terjadwal (APScheduler), serta reaksi otomatis terhadap peristiwa `push` dan `pull_request` GitHub.
- **Persistent Memory & Checkpointing:** Riwayat percakapan dan status eksekusi graf disimpan secara transaksional menggunakan `AsyncPostgresSaver`.

## 🛠️ Tech Stack
- **Orchestration & LLM:** LangGraph, LangChain, Google Gemini 3.5 Flash-Lite
- **Backend & Realtime:** FastAPI, Uvicorn, WebSockets, APScheduler
- **Database:** PostgreSQL (`psycopg3`, SQLAlchemy, JSONB schema)
- **Integrations:** `python-telegram-bot`, GitHub REST API & HMAC-SHA256 Webhooks
- **Frontend:** Vanilla HTML5 Canvas (Pixel Art Engine) & CSS Grid

## 🚀 Cara Menjalankan
1. Salin konfigurasi lingkungan ke `.env` (`DB_*`, `TELEGRAM_BOT_TOKEN`, `GEMINI_API_KEY`, `GITHUB_TOKEN`, `WEBHOOK_PORT=8085`).
2. Aktifkan *virtual environment* dan instal dependensi:
   ```bash
   pip install -r requirements.txt
