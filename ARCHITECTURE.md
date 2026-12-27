# Архітектура `gdrive-b2-backup`

Цей документ описує будову мікросервісу, взаємодію компонентів усередині контейнера, життєвий цикл бекапу та модель безпеки.

---

## 1. Загальна схема

```text
  [Браузер адміна]               [Prometheus]
         │ HTTP :8080                  │ GET /metrics
         ▼                             ▼
┌──────────────────────────────────────────────────────────┐
│  Docker-контейнер: gdrive-b2-backup                      │
│                                                          │
│  [Uvicorn + FastAPI]  ◄──►  [APScheduler (Cron)]         │
│          │                           │                   │
│          ▼                           ▼                   │
│  [SQLite: /app/data/backup.db]   [rclone_runner]         │
│                                      │                   │
│                              (async subprocess)          │
│                                      ▼                   │
│                                  [rclone]                │
└──────────────────────────────────────┼───────────────────┘
                                       │ HTTPS (stream)
               ┌───────────────────────┴───────────────────────┐
               ▼ (Read-Only API)                               ▼ (Write API)
      [Google Drive API]                              [Backblaze B2 / S3]
    (папки, розшарені на                             bucket: <B2_BUCKET>
  Service Account як Viewer)                         ├── <prefix>/current/
                                                     └── <prefix>/snapshots/<ts>/
```

---

## 2. Складові проєкту

| Компонент | Файл | Роль |
|---|---|---|
| **Web UI & REST API** | `app/main.py`, `app/templates/index.html` | FastAPI-додаток на Uvicorn. Надає веб-інтерфейс для керування таргетами, ручного запуску (`Backup Now`, `Dry-Run`), перегляду історії запусків та ендпоінт `/metrics`. |
| **Cron-планувальник** | `app/scheduler.py` | `AsyncIOScheduler` (APScheduler) у таймзоні `UTC`. Завантажує всі активні таргети з SQLite при старті та автоматично оновлює розклад при додаванні/видаленні таргетів. |
| **Рушій бекапу** | `app/rclone_runner.py` | Будує змінні середовища `RCLONE_CONFIG_*` на льоту, запускає `rclone sync` як асинхронний підпроцес, парсить JSON-статистику та надсилає webhook-алерти при помилках. |
| **База даних** | `app/db.py` | SQLite (`WAL`-режим) у `/app/data/backup.db` з двома таблицями: `targets` (налаштування папок і кронів) та `backup_runs` (історія запусків, метрики, логи). |
| **Конфігурація** | `app/config.py` | Читає `.env` через `pydantic-settings`. |

---

## 3. Що відбувається при старті контейнера

1. Docker монтує томи:
   - `./data → /app/data` (rw) — зберігає `backup.db` між перезапусками й оновленнями образу.
   - `./secrets → /app/secrets` (ro) — монтується **тільки для читання**, містить `service-account.json`.
   - `.env` — передає ключі Backblaze B2 та параметри тюнінгу.
2. Запускається `uvicorn app.main:app --host 0.0.0.0 --port 8080`.
3. У `lifespan` (`app/main.py`):
   - `init_db()` ініціалізує/мігрує схему SQLite.
   - `scheduler.start()` + `reload_schedules()` реєструє Cron-задачі для всіх активних таргетів.

---

## 4. Життєвий цикл одного бекапу

1. **Блокування (`asyncio.Lock`):** для кожного `target_id` існує окремий lock. Якщо бекап цієї папки вже триває, повторний запуск не стартує (захист від накладання джобів).
2. **Фіксація старту:** у `backup_runs` створюється запис зі статусом `running` та унікальним `snapshot_id` (`YYYY-MM-DD_HH-MM-SS`).
3. **Динамічний конфіг `rclone` у пам'яті:** файл `rclone.conf` не потрібен — усі параметри передаються через `env` дочірнього процесу (`RCLONE_CONFIG_GDRIVE_*` та `RCLONE_CONFIG_B2_*`).
4. **Стрімінг Google Drive → Backblaze B2:**
   - `rclone sync` з `--fast-list` швидко отримує дерево файлів (оптимізовано для 7 000+ файлів).
   - Нові та змінені файли стрімляться напряму через RAM у Backblaze B2 — локальний диск сервера не використовується під кеш файлів.
   - Змінені або видалені на Google Диску файли перед оновленням `current/` переносяться у `snapshots/<snapshot_id>/` (`--backup-dir`).
   - Нативні Google Docs/Sheets/Slides експортуються у `docx,xlsx,pptx`.
   - Якщо видалено більше файлів, ніж `max_delete` (за замовчуванням `500`), синк аварійно зупиняється.
5. **Завершення та моніторинг:**
   - Парситься JSON-статистика `rclone` (`files_transferred`, `files_checked`, `files_deleted`, `bytes_transferred`), записується статус `success`/`failed` та останні 20 KB логу в SQLite.
   - При помилці відправляється повідомлення на `ALERT_WEBHOOK_URL` (якщо задано).
   - Ендпоінт `GET /metrics` одразу віддає оновлені метрики для Prometheus.

---

## 5. Трирівнева модель безпеки для Google Drive

Сервіс гарантовано не може змінити або видалити файли в джерелі (Google Drive):
1. **ACL у Google Drive:** папки розшарюються на Service Account виключно з роллю **Viewer (Читач)**.
2. **OAuth Scope:** у `app/rclone_runner.py` жорстко зашито `RCLONE_CONFIG_GDRIVE_SCOPE=drive.readonly`.
3. **Напрямок `rclone sync`:** Google Drive завжди є `source` (тільки читання), Backblaze B2 — `destination`.
