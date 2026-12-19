# System Architecture

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Frontend | React | 19.x |
| Build Tool | Vite | 8.x |
| Styling | Bootstrap 5 + Custom CSS | 5.3.8 |
| Charts | Chart.js + react-chartjs-2 | 4.5.1 / 5.3.1 |
| HTTP Client | Axios | 1.18.x |
| Backend | Spring Boot | 3.5.3 |
| Language | Java | 21 |
| Database | PostgreSQL | - |
| Auth | JWT (jjwt 0.12.7) | - |
| Build | Maven | 3.9.16 |

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────┐
│                    Browser (React SPA)                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │ Home Page│  │ Login/   │  │ Customer │  │ Admin   │ │
│  │          │  │ Register │  │ Dashboard│  │Dashboard│ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
│         │            │              │              │      │
│         └────────────┴──────────────┴──────────────┘      │
│                            │                              │
│                    ┌───────┴───────┐                      │
│                    │   AuthContext │ (JWT stored in       │
│                    │   (useAuth)   │  localStorage)       │
│                    └───────┬───────┘                      │
│                            │                              │
│                    ┌───────┴───────┐                      │
│                    │  Axios Client │                      │
│                    │ (baseURL: /api)│                     │
│                    │ + 401 handler │                      │
│                    └───────┬───────┘                      │
└────────────────────────────┼──────────────────────────────┘
                             │ HTTP Requests
                             │ (Authorization: Bearer <token>)
                             ▼
┌──────────────────────────────────────────────────────────┐
│              Vite Dev Proxy (localhost:5173)              │
│              → Forward /api to localhost:8080            │
└──────────────────────────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│              Spring Boot Backend (localhost:8080)         │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │              Security Layer                        │  │
│  │  ┌─────────────┐  ┌────────────┐  ┌───────────┐   │  │
│  │  │JwtAuthFilter│→ │SecurityCfg│→ │CORS Config│   │  │
│  │  └─────────────┘  └────────────┘  └───────────┘   │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                               │
│  ┌────────────────────────────────────────────────────┐  │
│  │              REST Controllers                      │  │
│  │  ┌────────────────┐  ┌────────────────────────┐   │  │
│  │  │ AuthController │  │  ShipmentController    │   │  │
│  │  │ /api/auth/*    │  │  /api/shipments/*      │   │  │
│  │  └────────────────┘  └────────────────────────┘   │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                               │
│  ┌────────────────────────────────────────────────────┐  │
│  │              Service Layer                         │  │
│  │  ┌──────────┐  ┌──────────────┐  ┌──────────┐    │  │
│  │  │UserService│  │ShipmentService│  │JwtService│   │  │
│  │  └──────────┘  └──────────────┘  └──────────┘    │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                               │
│  ┌────────────────────────────────────────────────────┐  │
│  │              Data Layer (JPA / Hibernate)          │  │
│  │  ┌──────────┐  ┌──────────────┐  ┌─────────────┐ │  │
│  │  │UserRepo  │  │ShipmentRepo  │  │TrackingEvt  │  │  │
│  │  │          │  │              │  │  Repo       │  │  │
│  │  └──────────┘  └──────────────┘  └─────────────┘ │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                               │
│                           ▼                               │
│              ┌──────────────────────┐                     │
│              │    PostgreSQL DB     │                     │
│              │    shiptrack_db      │                     │
│              └──────────────────────┘                     │
└──────────────────────────────────────────────────────────┘
```

## Component Interaction

1. User interacts with React SPA (Vite dev server at :5173)
2. Axios automatically attaches JWT from localStorage to all requests
3. Vite proxies `/api/*` requests to Spring Boot at :8080
4. `JwtAuthenticationFilter` validates the JWT token on each request
5. Controllers delegate to service layer for business logic
6. Services interact with JPA repositories for data access
7. PostgreSQL stores all persistent data
