# User Workflows

## 1. Authentication Flow

```
[User]                    [Frontend]                  [Backend]
  │                          │                          │
  │── Register (name,       │                          │
  │   email, phone, pass)   │── POST /api/auth/register │
  │                          │─────────────────────────►│
  │                          │                          │── Validate input
  │                          │                          │── Check email uniqueness
  │                          │                          │── Hash password (BCrypt)
  │                          │                          │── Save user with role=USER
  │                          │◄── { message, role } ────│
  │◄── Success alert ───────│                          │
  │                          │                          │
  │── Navigate to /login     │                          │
  │                          │                          │
  │── Login (email, pass)   │── POST /api/auth/login    │
  │                          │─────────────────────────►│
  │                          │                          │── Find user by email
  │                          │                          │── Verify password
  │                          │                          │── Generate JWT token
  │                          │◄── { token, role,       │
  │                          │      name, message } ────│
  │                          │                          │
  │                          │── Save token to localStorage
  │                          │── Update AuthContext
  │                          │                          │
  │                          │── Redirect:
  │                          │   ADMIN → /admin
  │                          │   SUPPORT_ASSISTANT → /support
  │                          │   DELIVERY_OPERATOR → /delivery-operator
  │                          │   USER  → /customer
```

## 2. Customer Dashboard Flow (Tab-based)

```
┌─────────────────────────────────────────────────────┐
│                    Customer Navbar                   │
│  [Dashboard]  [My Orders]  [Track]    [Logout]      │
└─────────────────────────────────────────────────────┘

┌─ Tab: Dashboard ─────────────────────────────────────┐
│  ┌──────────────┐  ┌──────────────────────────────┐  │
│  │Current       │  │  Track Shipment Form          │  │
│  │Shipment Card │  │  [TRK________] [Track]        │  │
│  │              │  │                              │  │
│  │ TRK123456    │  │  Result: Status, Progress     │  │
│  │ Status:      │  │  Timeline events              │  │
│  │ Progress:75% │  │                              │  │
│  └──────────────┘  └──────────────────────────────┘  │
└─────────────────────────────────────────────────────┘

┌─ Tab: My Orders ─────────────────────────────────────┐
│  [+ New Order]                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │ Tracking ID │ Receiver │ Destination │ Status   │ │
│  │─────────────┼──────────┼─────────────┼──────────│ │
│  │ TRK123456   │ John     │ 123 Main St │ Delivered│ │
│  │ TRK123457   │ Jane     │ 456 Oak Ave │ InTransit│ │
│  └─────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘

┌─ Tab: Track Shipment ────────────────────────────────┐
│  [TRK________] [Track]                               │
│  Result card with full details                       │
└─────────────────────────────────────────────────────┘
```

## 3. Admin Dashboard Flow

```
┌──────────────────────────────────────────────────────┐
│                    Admin Navbar                       │
│  ShipTrack-Pro  [🔍 Search...]  [🔔]  [Avatar]       │
└──────────────────────────────────────────────────────┘

┌─ Welcome Back, Admin ────────────────────────────────┐
│ Here's a quick overview of today's activities.       │
└──────────────────────────────────────────────────────┘

┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ Total: 150   │ │ In Transit:45│ │Delivered: 80 │ │ Pending: 20  │
└──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘

┌──────────────────────────┐ ┌────────────────────────┐
│ Quick Actions            │ │ Delivery Progress       │
│ [+ Create Shipment]      │ │ ████████ Delivered 53%  │
│ [📍 Live Tracking]       │ │ ██████ In Transit 30%   │
│ [📊 Analytics]           │ │ ████ Pending 13%        │
│ [📦 Inventory]           │ └────────────────────────┘
└──────────────────────────┘ ┌────────────────────────┐
                             │ Shipment Analytics      │
┌─ Recent Shipments ────────┐│   📈 (Chart.js Line)    │
│ [+ Add Shipment]          ││                         │
│ TRK123456 │ Sender │ Rec  │└────────────────────────┘
│ Status: [▼ dropdown]      │
└───────────────────────────┘
```

## 4. Shipment Creation Flow

```
[User clicks "+ Create Shipment"]
         │
         ▼
[Fill form: Sender Name, Receiver Name, Delivery Address]
         │
         ▼
[Submit → POST /api/shipments]
         │
         ▼
[Backend generates tracking number (TRK + 6 digits)]
[Creates shipment with status = CREATED]
[Creates initial tracking event]
         │
         ▼
[Returns full shipment object with tracking number]
         │
         ▼
[UI shows shipment in the table/list immediately]
```

## 5. Shipment Tracking Flow

```
[User enters tracking number]
         │
         ▼
[GET /api/shipments/track/{trackingNumber}]
         │
         ▼
[Backend looks up shipment + all tracking events]
         │
         ▼
[Returns shipment with full event timeline]
         │
         ▼
[UI displays:
  - Tracking number & current status badge
  - Progress bar
  - Sender/Receiver/Address
  - Event timeline (status + timestamp)
]
```

## 6. Admin Status Update Flow

```
[Admin changes status dropdown on a shipment]
         │
         ▼
[PATCH /api/shipments/{id}/status]
  Body: { status: "IN_TRANSIT", latitude, longitude }
         │
         ▼
[Backend validates status is valid
 Updates shipment.status
 Creates new TrackingEvent
 Returns updated shipment]
         │
         ▼
[Table row updates with new status badge]
[Dashboard stats refresh automatically]
```

## 7. Delivery Operator Delivery Flow

```
[Delivery Operator logs in → /delivery-operator]
         │
         ▼
[Deliveries table lists all shipments (filterable by status)]
         │
         ▼
[Operator clicks "Mark Out for Delivery" (only status allowed)]
  PATCH /api/shipments/{id}/status { status: "OUT_FOR_DELIVERY" }
         │
         ▼
[Shipment is OUT_FOR_DELIVERY → row shows "Deliver" button]
         │
         ▼
[Operator delivers the package, opens "Deliver" modal:
  Recipient Name + Signature Pad + Item Image upload + Method + Notes]
         │
         ▼
[POST /api/shipments/{id}/proof-of-delivery]
         │
         ▼
[Backend stores signature + SHA-256 hash, item image + SHA-256 hash,
 POD status = PENDING, shipment auto-marked DELIVERED + DELIVERED event]
```

## 8. Proof of Delivery Verification Flow (Admin)

```
[Admin dashboard → Proof of Delivery tab]
         │
         ▼
[PodPanel lists all captured PODs (with captured-by operator)]
         │
         ▼
[Admin clicks "View / Verify" → sees the delivered item image +
 the digital signature, integrity badges, recipient, timestamps]
         │
         ▼
[Admin chooses VERIFIED or REJECTED (+ notes)
  PATCH /api/proof-of-delivery/{id}/verify]
         │
         ▼
[POD status updated; cannot be re-verified]

Note: SUPPORT_ASSISTANT can only VIEW signatures/PODs.
      DELIVERY_OPERATOR is the only role that can capture them.
```

## 9. Delivery Operator Management Flow (Admin)

```
[Admin dashboard → Delivery Operators tab]
         │
         ▼
[OperatorsPanel lists DELIVERY_OPERATOR accounts]
         │
         ▼
["+ Add Operator" → CreateOperatorModal (name, email, phone, password)
  POST /api/users/operators]
         │
         ▼
[New operator can log in with the provided credentials]
[Admin can delete an operator account anytime]
```
