# TheBioMotel — Integrated Hospitality Management System

**Version 1.1** | Kigali, Rwanda

A complete full-stack hospitality platform for room bookings, restaurant ordering, events, live chat, and management dashboards.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Java 17, Spring Boot 3.2.3 |
| Frontend | Next.js 14, TypeScript, Tailwind CSS |
| Database | PostgreSQL 15 |
| Cache/Queue | Redis |
| Real-time | WebSocket (STOMP) |
| Auth | JWT + OAuth2 (Google/Facebook) |
| Payment | MTN MoMo Pay API |
| Container | Docker + Docker Compose |

---

## Project Structure

```
thebio-motel/
├── backend/                    # Spring Boot API
│   ├── src/main/java/com/thebio/motel/
│   │   ├── config/             # Security, WebSocket, Swagger
│   │   ├── controller/         # REST endpoints
│   │   ├── dto/                # Request/Response DTOs
│   │   ├── model/              # JPA entities + enums
│   │   ├── repository/         # Spring Data repositories
│   │   ├── security/           # JWT filter + OAuth2 handler
│   │   └── service/            # Business logic
│   ├── src/main/resources/
│   │   ├── application.yml     # Configuration
│   │   └── db/migration/       # Flyway SQL migrations
│   ├── Dockerfile
│   └── pom.xml
├── frontend/                   # Next.js app
│   ├── app/                    # App Router pages
│   │   ├── (admin)/admin/      # Admin dashboard
│   │   ├── (staff)/staff/      # Staff dashboard
│   │   ├── (customer)/         # Customer pages
│   │   ├── (auth)/             # Login/Register
│   │   └── (public)/           # Public pages
│   ├── components/             # Shared components
│   ├── lib/api.ts              # Axios API client
│   ├── store/                  # Zustand state
│   ├── types/index.ts          # TypeScript types
│   ├── Dockerfile
│   └── package.json
├── nginx/nginx.conf            # Reverse proxy config
├── docker-compose.yml          # Development
├── docker-compose.prod.yml     # Production
└── .env.example                # Environment template
```

---

## Prerequisites

- **Java 17** (JDK)
- **Node.js 20+**
- **PostgreSQL 15+**
- **Redis 7+**
- **Docker & Docker Compose** (for containerized setup)
- **Maven 3.9+**

---

## Quick Start (Docker Compose)

### 1. Clone and configure

```bash
git clone <repo-url> thebio-motel
cd thebio-motel
cp .env.example .env
```

Edit `.env` with your values:

```env
# Required
DB_PASSWORD=your_secure_password
JWT_SECRET=your_64_char_secret_here
MOMO_PRIMARY_KEY=your_mtn_momo_key

# Optional (for OAuth2)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Optional (for Maps)
NEXT_PUBLIC_GOOGLE_MAPS_KEY=your_maps_api_key
```

### 2. Start all services

```bash
docker compose up --build
```

Services start on:
- **Frontend**: http://localhost:3002
- **Backend API**: http://localhost:8082
- **Swagger UI**: http://localhost:8082/swagger-ui/index.html
- **PostgreSQL**: localhost:5432
- **Redis**: localhost:6379

### 3. Default Admin Account

After first startup, register an account then manually set `role = 'ADMIN'` in the database:

```sql
UPDATE users SET role = 'ADMIN' WHERE email = 'your@email.com';
```

---

## Local Development (Without Docker)

### Backend

```bash
cd backend

# Create database
createdb thebio_motel

# Set environment variables
export DB_URL=jdbc:postgresql://localhost:5432/thebio_motel
export DB_USERNAME=postgres
export DB_PASSWORD=password
export JWT_SECRET=your-64-char-secret
export APP_FRONTEND_URL=http://localhost:3002

# Run
mvn spring-boot:run
```

API available at: http://localhost:8082

### Frontend

```bash
cd frontend
npm install

# Create .env.local
echo "NEXT_PUBLIC_API_URL=http://localhost:8082" > .env.local

npm run dev
```

Frontend at: http://localhost:3002

---

## Environment Variables

### Backend (application.yml / ENV)

| Variable | Required | Description |
|----------|----------|-------------|
| `DB_URL` | Yes | PostgreSQL JDBC URL |
| `DB_USERNAME` | Yes | Database username |
| `DB_PASSWORD` | Yes | Database password |
| `JWT_SECRET` | Yes | 64+ char secret for JWT signing |
| `JWT_EXPIRATION` | No | Token expiry ms (default: 86400000) |
| `APP_FRONTEND_URL` | Yes | Frontend URL for OAuth2 redirect |
| `APP_UPLOADS_DIR` | No | Upload directory (default: ./uploads) |
| `MOMO_BASE_URL` | No | MTN MoMo API base URL |
| `MOMO_PRIMARY_KEY` | No | MoMo subscription key |
| `MOMO_TARGET_ENV` | No | `sandbox` or `production` |
| `GOOGLE_CLIENT_ID` | No | Google OAuth2 client ID |
| `GOOGLE_CLIENT_SECRET` | No | Google OAuth2 client secret |
| `MAIL_HOST` | No | SMTP host (for emails) |
| `MAIL_USERNAME` | No | SMTP username |
| `MAIL_PASSWORD` | No | SMTP password |

### Frontend (.env.local)

| Variable | Required | Description |
|----------|----------|-------------|
| `NEXT_PUBLIC_API_URL` | Yes | Backend API base URL |
| `NEXT_PUBLIC_GOOGLE_MAPS_KEY` | No | Google Maps Embed API key |

---

## API Documentation

Swagger UI is available at `/swagger-ui/index.html` when the backend is running.

### Key Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/v1/auth/register` | None | Register new user |
| POST | `/api/v1/auth/login` | None | Login |
| GET | `/api/v1/rooms` | None | List all rooms |
| POST | `/api/v1/bookings` | Customer | Create booking |
| GET | `/api/v1/bookings/my` | Customer | My bookings |
| GET | `/api/v1/menu` | None | Menu items |
| POST | `/api/v1/orders` | Customer | Place order |
| GET | `/api/v1/events/upcoming` | None | Upcoming events |
| POST | `/api/v1/events/{id}/tickets/purchase` | Customer | Buy ticket |
| GET | `/api/v1/reports/dashboard` | Staff/Admin | Dashboard stats |
| GET | `/api/v1/reports?period=daily` | Staff/Admin | Revenue reports |

---

## User Roles

| Role | Access |
|------|--------|
| `CUSTOMER` | Book rooms, order food, buy tickets, chat support |
| `STAFF` | Manage bookings/orders, view reports, handle chat |
| `ADMIN` | Full access + user management, reports, nightclub management |

### Promoting a User to Staff

Via Admin Dashboard: Admin → Users & Staff → Promote button → Select department → Confirm

Via SQL:
```sql
UPDATE users SET role = 'STAFF', department = 'RECEPTION', verified = true
WHERE email = 'staff@thebiomotel.rw';
```

---

## Room Pricing

| Duration | Price |
|----------|-------|
| 1 Hour | 10,000 RWF |
| 3 Hours | 12,000 RWF |
| Overnight | 15,000 RWF (until 10:00 AM) |

Late checkout (after 10:00 AM) automatically bills an additional overnight charge.

---

## WebSocket (Chat)

Connect to: `ws://localhost:8082/ws/chat` (SockJS)

Subscribe to:
- `/topic/chat/{roomId}` — room messages
- `/user/{userId}/queue/notifications` — user notifications

Send to: `/app/chat.send` with `ChatMessageRequest`

---

## Support

- **Location**: KN 196 St, Kigali, Rwanda
- **Phone**: +250 796 881 882
- **Email**: info@thebiomotel.rw
# TheBioMotelManagement
