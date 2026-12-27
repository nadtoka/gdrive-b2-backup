# GDrive → Backblaze B2 Backup (`gdrive-b2-backup`)

Self-hosted мікросервіс на **Python (FastAPI) + rclone** для автоматичного періодичного бекапу папок **Google Drive** та **Shared Drives (Спільних дисків)** напряму в **Backblaze B2** (або будь-яке S3-сумісне сховище).

Оптимізований для великих папок (**7 000+ файлів і більше**), працює в режимі **100% Read-Only** для Google Drive і не потребує локального диска під зберігання копій файлів.

---

## 1. Архітектура та складові системи

> Детальний опис архітектури, схеми потоків та життєвого циклу бекапу: **[ARCHITECTURE.md](./ARCHITECTURE.md)**.

Увесь сервіс запакований в один Docker-контейнер і складається з таких компонентів:

| Компонент | Файл / Технологія | За що відповідає |
|---|---|---|
| **Web UI + REST API** | `app/main.py`, `app/templates/index.html` (FastAPI + Jinja2 + Tailwind) | Веб-інтерфейс для додавання папок, ручного запуску (`Backup Now` / `Dry-Run`), перегляду історії запусків та логів. |
| **Рушій синхронізації** | `app/rclone_runner.py` (`rclone`) | Динамічно формує конфіг через змінні середовища і стрімить файли напряму з Google Drive API у Backblaze B2 без проміжного збереження на локальний диск. |
| **Планувальник (Cron)** | `app/scheduler.py` (APScheduler) | Автоматично запускає бекап кожного таргета за його власним Cron-розкладом (UTC). Розклад оновлюється автоматично при додаванні/видаленні таргетів. |
| **База даних** | `app/db.py` (SQLite у `./data/backup.db`) | Зберігає список підключених папок (таргетів), їхні розклади, історію всіх запусків, статистику та логи. |
| **Конфігурація** | `app/config.py`, `.env` | Ключі Backblaze B2, шлях до Google Service Account JSON, параметри паралелізму (`RCLONE_TRANSFERS`, `RCLONE_CHECKERS`), webhook-алерти. |
| **Моніторинг** | Ендпоінт `GET /metrics` | Віддає метрики у форматі **Prometheus** (статус останнього бекапу, кількість переданих файлів, байти, тривалість). |

---

## 2. Як дані зберігаються у Backblaze B2

Для кожної підключеної папки (наприклад, із префіксом `finance-docs`) у бакеті Backblaze B2 створюється така структура:

```text
<B2_BUCKET>/
└── finance-docs/
    ├── current/                          # Актуальне дзеркало папки Google Drive
    │   ├── report-2026.xlsx
    │   └── contracts/
    └── snapshots/                        # Архів змінених та видалених файлів (--backup-dir)
        ├── 2026-12-27_02-00-00/
        │   └── report-2026.xlsx          # Попередня версія файлу перед перезаписом
        └── 2026-12-28_02-00-00/
            └── deleted-file.pdf          # Файл, який хтось видалив на Google Диску
```

**Ключові механізми безпеки:**
- **100% Read-Only доступ (`drive.readonly`):** сервіс фізично не може змінити або видалити жодного файлу на Google Диску.
- **Захист від масового видалення (`Max Delete Guard` / `--max-delete`):** якщо на Google Диску раптово видалили більше ніж `N` файлів за один раз (за замовчуванням `500`), бекап переривається з помилкою і (за наявності `ALERT_WEBHOOK_URL`) надсилає алерт.
- **Автоматична конвертація Google Docs:** нативні Google Docs, Sheets та Slides автоматично експортуються у формати `.docx`, `.xlsx`, `.pptx`.
- **Очищення старих снапшотів:** у налаштуваннях бакета Backblaze B2 можна додати **Lifecycle Rule** на префікс `snapshots/` (наприклад, видаляти файли старіші за 90 або 180 днів).

---

## 3. Покрокова інструкція: як підключити велику папку (7 000+ файлів)

Уявімо, що у вас є велика робоча папка на Google Диску і потрібно налаштувати її автоматичний щоденний бекап у Backblaze B2.

### Крок 1. Розшарте папку на сервісного бота (Read-Only)
1. Відкрийте потрібну папку в Google Drive (або Shared Drive).
2. Натисніть **Share (Поділитися)**.
3. Додайте email вашого Google Service Account (наприклад, `backup-bot@your-project.iam.gserviceaccount.com`).
4. Обов'язково оберіть роль **Viewer (Читач)** і натисніть **Share**.
   > *Порада:* якщо це Google Workspace і вам потрібно розшарити одразу багато папок — достатньо додати цього бота як Viewer у кореневу папку або у відповідний Shared Drive.

### Крок 2. Скопіюйте Folder ID з адресного рядка браузера
Відкрийте цю папку в браузері та подивіться на URL:
```text
https://drive.google.com/drive/folders/1A2b3C4d5E6f7G8h9I0jKlMnOpQrStUvW
                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                              Ось це і є Folder ID
```
Якщо це **Shared Drive (Спільний диск)** — скопіюйте ID з його URL і не забудьте поставити галочку **This is a Google Shared Drive** у Web UI.

### Крок 3. Додайте таргет у Web UI та налаштуйте Cron
Відкрийте веб-інтерфейс сервісу (наприклад, `http://<server-ip>:8223/`) і заповніть форму **Add Google Drive Target**:

1. **Target Name:** зрозуміла назва (наприклад, `Marketing Drive 7000+`).
2. **Google Drive Folder ID:** вставте скопійований ID папки з Кроку 2.
3. **OAuth Token JSON:** залиште порожнім (якщо використовуєте Service Account JSON).
4. **This is a Google Shared Drive:** поставте галочку, *тільки* якщо це корпоративний Спільний диск (Team Drive). Для звичайної розшареної папки залиште вимкненим.
5. **Backblaze B2 Prefix:** назва підпапки в бакеті B2 (наприклад, `gdrive/marketing`).
6. **Cron Schedule (UTC):** розклад автоматичного запуску. Приклади:
   - `0 2 * * *` — щодня о **02:00 UTC** (04:00 за Києвом взимку / 05:00 влітку).
   - `0 */6 * * *` — кожні **6 годин**.
   - `0 3 * * 0` — раз на тиждень, щонеділі о **03:00 UTC**.
   - `30 1 * * 1-5` — по буднях (пн–пт) о **01:30 UTC**.
7. **Max Delete Guard:** скільки максимум файлів дозволено видалити за один запуск (для папки на 7 000+ файлів оптимально `500`).
8. Натисніть **+ Add Backup Target** — Cron-задача активується автоматично одразу після збереження!

### Крок 4. Зробіть тестовий прогін (`Dry-Run`) та перший повний бекап
1. У таблиці **Configured Backup Targets** натисніть **Dry-Run** навпроти доданої папки.
   - Сервіс просканує всі 7 000+ файлів, перевірить доступи до Google Drive та B2, але **нічого не записуватиме**.
   - У таблиці **Recent Backup Runs** переконайтеся, що статус `success`, і натисніть **JSON / Log**, щоб перевірити список знайдених файлів.
2. Якщо `Dry-Run` пройшов чисто — натисніть **Backup Now** для першого повного бекапу.
   - Перший прогін на 7 000+ файлів може тривати від кількох хвилин до години (залежно від обсягу в ГБ).
   - Усі наступні запуски по Cron будуть **інкрементальними** — перевірятимуть тільки зміни за допомогою `--fast-list` і копіюватимуть лише нові/змінені файли.

---

## 4. Первинне розгортання на сервері (Docker Compose)

### 1. Підготовка Google Cloud Service Account (одноразово)
1. Зайдіть у [Google Cloud Console](https://console.cloud.google.com/) і створіть проєкт (наприклад, `gdrive-backup`).
2. Увімкніть **Google Drive API** (*APIs & Services → Library*).
3. Створіть сервісний акаунт (*IAM & Admin → Service Accounts → Create Service Account*). Ролі на кроці *Permissions (optional)* обирати **не потрібно** — просто натисніть *Continue → Done*.
4. Відкрийте створений акаунт → **Keys → Add Key → Create new key → JSON** і покладіть файл на сервер у:
   ```text
   ./secrets/service-account.json
   ```
   *(Опціонально: якщо не хочете створювати Service Account, можна авторизуватися локально через `rclone authorize "drive" "eyJzY29wZSI6ImRyaXZlLnJlYWRvbmx5In0"` і вставити JSON-токен у поле OAuth Token JSON у Web UI).*

### 2. Підготовка Backblaze B2 (одноразово)
1. Створіть окремий Private Bucket у Backblaze B2 (наприклад, `company-gdrive-backups`).
2. Створіть **Application Key** з доступом **тільки до цього бакета**.

### 3. Запуск контейнера
```bash
git clone https://github.com/nadtoka/gdrive-b2-backup.git
cd gdrive-b2-backup
mkdir -p data secrets
cp .env.example .env
chmod 600 .env secrets/service-account.json
```

Заповніть `.env`:
```env
APP_PORT=8223
B2_KEY_ID=your_key_id
B2_APPLICATION_KEY=your_application_key
B2_BUCKET=your-bucket-name
# Залиште порожнім для нативного B2 API (рекомендовано) або вкажіть S3 endpoint
B2_S3_ENDPOINT=
RCLONE_TRANSFERS=8
RCLONE_CHECKERS=16
MAX_DELETE_THRESHOLD=500
ALERT_WEBHOOK_URL=
```

Запустіть сервіс:
```bash
docker compose up -d --build
```

---

## 5. Відновлення файлів (Restore)

Оскільки файли в Backblaze B2 зберігаються у звичайній структурі папок (без пропрієтарних форматів):
- **Швидке відновлення 1–2 файлів:** зайдіть у веб-консоль Backblaze B2 → ваш бакет → `<prefix>/current/` (або `<prefix>/snapshots/<дата>/`, якщо файл був видалений чи перезаписаний) і скачайте потрібний файл.
- **Масове відновлення папки через CLI:**
  ```bash
  # Скачати папку з B2 на локальний диск або сервер:
  rclone copy b2:<bucket>/<prefix>/current/some-folder ./restored-folder
  ```

---

## 6. Моніторинг (Prometheus & Webhook)

- **Prometheus `/metrics`:**
  - `gdrive_backup_target_status{target_id, target_name}` — `1` якщо останній бекап успішний, `0` якщо була помилка.
  - `gdrive_backup_last_files_transferred` — кількість переданих файлів в останньому запуску.
  - `gdrive_backup_last_bytes_transferred` — обсяг переданих даних у байтах.
  - `gdrive_backup_last_duration_seconds` — тривалість останнього бекапу в секундах.
- **Webhook-алерти:** вкажіть `ALERT_WEBHOOK_URL` у `.env` (підходить Slack / Discord webhook) — сервіс автоматично надішле сповіщення при падінні бекапу або спрацюванні `Max Delete Guard`.
