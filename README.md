# 🎬 Video Streaming Platform

Film va seriallarni tomosha qilish uchun to'liq backend platforma. Videolar **Telegram kanallarida** saqlanadi va **Go'da yozilgan MTProto streamer** orqali brauzerga HTTP Range so'rovlari bilan uzatiladi. **Django** esa foydalanuvchilar, kontent katalogi, real-time chat va **AI yordamchi**ni boshqaradi. Kontent **semantik qidiruv (RAG uchun retrieval qatlami)** orqali ma'nosi bo'yicha topiladi.

## ✨ Asosiy imkoniyatlar

- **Telegram asosidagi video saqlash** — videolar uchun alohida video-hosting kerak emas, fayl Telegram kanalida turadi.
- **Go MTProto streamer** — bir nechta bot tokenlari pool'i (round-robin), HTTP `Range` (seek) qo'llab-quvvatlashi, `file_reference` eskirganda avtomatik yangilash.
- **Django REST API** — filmlar, seriallar, epizodlar, janrlar, izohlar, baholar, sevimlilar, ko'rishni davom ettirish (watch progress).
- **Semantik qidiruv (RAG)** — Gemini embedding + PostgreSQL `pgvector` (HNSW, cosine) orqali ma'no bo'yicha qidiruv.
- **Django Channels** — WebSocket orqali real-time chat xonalari va AI agent kanali, JWT autentifikatsiya bilan.
- **AI ovozli/matnli yordamchi** — foydalanuvchi buyrug'ini (masalan "videoni 10 soniya oldinga o'tkaz") LLM tool-calling orqali front-end amaliyotiga aylantiradi.
- **Celery + RabbitMQ** — kontent indekslash kabi og'ir ishlar fon rejimida.
- **Autentifikatsiya** — email kod bilan kirish/ro'yxatdan o'tish, Google login, JWT (SimpleJWT).
- **Swagger / ReDoc** hujjatlari.
- **Docker Compose** va **GitHub Actions** orqali deploy.

## 🏗️ Arxitektura

```
                         ┌────────────────────────────┐
   Brauzer / Frontend ──▶│  Django (Daphne / ASGI)    │
     │   │               │  REST API + Channels (WS)  │
     │   │               └──┬─────────┬─────────┬─────┘
     │   │ WebSocket        │         │         │
     │   └──────────────────┘         │         │
     │                          PostgreSQL    Redis ─ channel layer + cache
     │                          + pgvector    RabbitMQ ─ Celery broker
     │                                          │
     │   GET /v1/movie/{id}/stream/             ▼
     │   (302 redirect)                   Celery worker ──▶ Gemini embeddings
     │                                    (indekslash)
     ▼
┌──────────────────┐   MTProto    ┌───────────────────┐
│  Go Streamer     │─────────────▶│ Telegram kanallari│
│  /stream, /health│◀─────────────│ (video fayllar)   │
└──────────────────┘              └───────────────────┘
```

**Oqim (video ko'rish):**
1. Frontend `<video src="/v1/movie/{id}/stream/">` ni ishlatadi.
2. Django filmning `telegram_channel` va `telegram_message_id` qiymatlarini topib, Go streamerga `302` redirect qiladi.
3. Go streamer botlardan birini tanlaydi, xabardagi hujjatni MTProto orqali topadi va so'ralgan bayt oralig'ini `206 Partial Content` bilan qaytaradi.

## 🧰 Texnologiyalar

| Qatlam | Texnologiyalar |
|---|---|
| Streamer | Go 1.25, [`gotd/td`](https://github.com/gotd/td) (Telegram MTProto) |
| Backend | Python 3.12, Django 6, Django REST Framework, SimpleJWT, Djoser, drf-yasg / drf-spectacular, django-filter, django-cors-headers |
| Real-time | Django Channels 4, `channels-redis`, Daphne (ASGI) |
| RAG / AI | `pgvector` (HNSW), Google Gemini `gemini-embedding-001` (768 o'lcham), LangChain, Groq (`ChatGroq`, standart model `llama-3.1-8b-instant`) |
| Fon vazifalari | Celery 5, RabbitMQ |
| Ma'lumotlar | PostgreSQL 15 (`pgvector/pgvector:pg15`), Redis 7 |
| DevOps | Docker, Docker Compose, GitHub Actions |

## 📁 Loyiha tuzilmasi

```
.
├── docker-compose.yml          # postgres, redis, rabbitmq, go-streamer, django x2, celery
├── requirements.txt
├── .github/workflows/          # Go binary build + Django CD (SSH orqali deploy)
├── go-backend/                 # Go MTProto video streamer
│   ├── main.go
│   ├── Dockerfile
│   ├── .env.example
│   └── go-streamer-api-docs.md
└── django-backend/
    ├── config/                 # settings, asgi, celery, urls
    ├── apps/
    │   ├── main/               # foydalanuvchi, film, serial, epizod, janr, izoh, baho, sevimlilar
    │   ├── chat_api/           # WebSocket consumers, JWT middleware, xabarlar
    │   ├── llm/                # RAG (SearchIndex), embedding, AI agent, Celery tasks
    │   └── dashboard_video/    # kontentni Telegramga yuklash/saqlash servislari
    ├── backend-docs/           # backend API hujjati
    └── frontend-docs/          # frontend uchun qo'llanmalar
```

---

## 🔎 RAG — semantik qidiruv

Kontent sarlavhasi va tavsifi vektorga aylantirilib, PostgreSQL'da `pgvector` bilan saqlanadi, so'rov ham vektorga aylantirilib eng yaqin natijalar olinadi.

**Indekslash (avtomatik):**
- `Movie` yoki `Series` saqlanganda (`post_save`) Django signal Celery vazifasi `index_content_task` ni ishga tushiradi.
- Vazifa `"{title}. {description}"` matnidan Gemini orqali **768 o'lchamli** embedding hosil qiladi va `SearchIndex` jadvaliga yozadi.
- Kontent o'chirilganda (`post_delete`) `unindex_content_task` indeksni tozalaydi.

**Qidirish:**
```
GET /v1/embedding_search/search/?q=<matn>&limit=<1-50>
```
`q` embedding'ga aylantiriladi va `CosineDistance` bo'yicha saralanib, eng yaqin kontent qaytariladi. Indeks: `HnswIndex` (`vector_cosine_ops`, `m=16`, `ef_construction=64`).

## 🤖 AI agent (WebSocket)

`ws/agent/<session_id>/` kanali orqali foydalanuvchi matnli buyruq yuboradi, agent esa mos **tool**'ni tanlab, front-end bajarishi kerak bo'lgan amalni qaytaradi.

- **Tool guruhlari:** `player` (pauza, seek, ovoz, tezlik, subtitr, keyingi epizod), `page` (navigatsiya, scroll, mavzu), `form` (matn kiritish, tugma bosish), `content` (qidirish, janr bo'yicha filtr, trend, tavsiya).
- **Token tejash:** buyruqdagi kalit so'zlarga qarab faqat kerakli tool guruhlari modelga yuboriladi.
- **Groq kalit pool'i:** `GROQ_API_KEY`, `GROQ_API_KEY_2` … `GROQ_API_KEY_20` navbat bilan ishlatiladi; limitga tushgan kalit `retry-after` vaqtigacha o'tkazib yuboriladi.
- Javob turlari: `connected`, `status`, `action`, `response`, `error`.

**Xabar namunasi:**
```json
{ "message": "videoni 30 soniya oldinga o'tkaz" }
```

## 💬 Real-time chat (Django Channels)

| WebSocket | Vazifasi |
|---|---|
| `ws/chat/<room_name>/` | Chat xonasi: xabarlar DB'ga yoziladi, xona a'zolariga `group_send` orqali tarqatiladi, ulanganda tarix yuboriladi |
| `ws/agent/<session_id>/` | AI agent bilan muloqot |

**Autentifikatsiya:** token query-string orqali beriladi va `JWTAuthMiddleware` ichida lokal tekshiriladi:
```
ws://localhost:8000/ws/chat/test/?token=<ACCESS_TOKEN>
```
Token noto'g'ri yoki bo'lmasa, ulanish yopiladi. Channel layer — Redis (`channels_redis`).

---

## 🚀 Ishga tushirish

### Talablar
- Docker va Docker Compose
- Telegram API ma'lumotlari ([my.telegram.org](https://my.telegram.org)) va `@BotFather`dan bot token(lar)i
- Gemini va Groq API kalitlari

### 1. Klonlash
```bash
git clone https://github.com/soyibjonxomidjonov/video-streaming-plarform.git
cd video-streaming-plarform
```

### 2. Muhit o'zgaruvchilari

`django-backend/.env` (`docker-compose.yml` shu faylni o'qiydi):
```env
DATABASE_NAME=...
DATABASE_USER=...
USER_PASSWORD=...
DATABASE_HOST=postgres

CELERY_BROKER_URL=amqp://<RABBITMQ_USER>:<RABBITMQ_PASSWORD>@rabbitmq:5672//
CELERY_RESULT_BACKEND=redis://redis:6379/0
RABBITMQ_USER=...
RABBITMQ_PASSWORD=...

GEMINI_API_KEY=...
GROQ_API_KEY=...
GROQ_MODEL=llama-3.1-8b-instant
GOOGLE_CLIENT_ID=...
EMAIL_HOST_USER=...
EMAIL_HOST_PASSWORD=...

GO_STREAMER_BASE_URL=http://go-streamer:8081
```

`go-backend/.env`:
```env
TELEGRAM_APP_ID=...        # my.telegram.org
TELEGRAM_APP_HASH=...
BOT_TOKENS=token1,token2   # vergul bilan ajratilgan bir nechta bot
PORT=8081
```
> Ko'p bot — Telegram cheklovlariga tushmaslik va yukni taqsimlash uchun. Har so'rov botlar orasida round-robin tarzida taqsimlanadi.

### 3. Servislarni ishga tushirish
```bash
docker compose up -d --build
docker compose exec django python manage.py migrate
docker compose exec django python manage.py createsuperuser
```

> `pgvector` kengaytmasi `pgvector/pgvector:pg15` image'ida mavjud. Agar migratsiya kengaytma yo'qligi haqida xato bersa, bir marta `CREATE EXTENSION IF NOT EXISTS vector;` (va trigram indekslar uchun `pg_trgm`) ni bajaring.

### 4. Servis manzillari

| Servis | Port | Izoh |
|---|---|---|
| Django (Daphne) | `8000` (`django2` — `8002`) | REST API, WebSocket, Swagger (`/`), ReDoc (`/redoc/`), Admin (`/admin/`) |
| Go streamer | `8081` | `/stream`, `/health` |
| PostgreSQL | `5432` | |
| RabbitMQ | `5672`, UI `15672` | |
| Redis | ichki tarmoq | channel layer va kesh |

### 5. Tekshirish
```bash
curl http://localhost:8081/health
# OK | Active MTProto Workers: N
```

---

## 📡 API qisqacha

Barcha endpointlar `/v1/` prefiksi ostida. To'liq hujjat: Swagger (`/`) va `django-backend/backend-docs/backend-api-docs.md`.

**Autentifikatsiya**
| Metod | Yo'l | Tavsif |
|---|---|---|
| POST | `/v1/auth/login/` | Emailga tasdiqlash kodi yuborish |
| POST | `/v1/auth/code/verify/` | Kodni tasdiqlash |
| POST | `/v1/auth/register/` | Ro'yxatdan o'tish |
| POST | `/v1/auth/google/login` | Google orqali kirish |
| POST | `/v1/auth/token/refresh/`, `/v1/auth/token/verify/` | JWT yangilash / tekshirish |

**Kontent:** `movie`, `series`, `episode`, `genre`, `users`, `message` va ularga bog'liq `*-comments`, `*-favourite`, `*-rating`, `*-watchprogress` resurslari (DRF `ViewSet`).

**Qidiruv:** `GET /v1/embedding_search/search/?q=...&limit=...`

**Video oqimi**
```
GET /v1/movie/{id}/stream/      → 302 → Go streamer
GET /v1/episode/{id}/stream/    → 302 → Go streamer
```

**Go streamer (to'g'ridan-to'g'ri):**
```
GET /stream?channel=<telegram_kanal>&message_id=<xabar_id>
GET /health
```
Javob: `206 Partial Content`, `Accept-Ranges: bytes`, `Content-Range`. Frontend uchun oddiy `<video>` yetarli:
```html
<video controls preload="metadata">
  <source src="/v1/movie/1/stream/" type="video/mp4" />
</video>
```
Batafsil: [`go-backend/go-streamer-api-docs.md`](go-backend/go-streamer-api-docs.md).

## 🔄 CI/CD

- **`build-go-streamer.yml`** — `go-backend/**` o'zgarganda Go binary'ni (`linux/amd64`) yig'adi.
- **`django-cd.yaml`** — `main` branch'ga push bo'lganda serverga SSH orqali ulanadi, migratsiya va `collectstatic`ni bajaradi, Django konteynerlarini ketma-ket (uzilishsiz) qayta ishga tushiradi. Zarur secret'lar: `HOST_DNS`, `EC2_SSH_KEY`.

## 🛠️ Mahalliy ishlab chiqish (Docker'siz)

```bash
cd django-backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
daphne -p 8000 config.asgi:application      # HTTP + WebSocket
celery -A config worker --loglevel=info     # alohida terminalda

cd ../go-backend
go run main.go
```

## 📄 Litsenziya

[MIT](LICENSE)
