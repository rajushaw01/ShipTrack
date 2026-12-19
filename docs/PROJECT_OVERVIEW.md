# ShipTrack-Pro

## Project Objectives

ShipTrack-Pro is a full-stack shipment tracking application that enables businesses to manage logistics operations efficiently. The platform provides:

- **User registration & JWT-based authentication** with role-based access control (USER / ADMIN / SUPPORT_ASSISTANT / DELIVERY_OPERATOR)
- **Shipment lifecycle management** from creation through delivery
- **Real-time tracking** with location updates and status progression
- **Admin dashboard** with analytics, stats, and status management
- **Customer dashboard** for viewing orders and tracking shipments

## Logistics Workflows

### Shipment Lifecycle

```
CREATED → IN_TRANSIT → OUT_FOR_DELIVERY → DELIVERED
                                                   
CANCELLED (can transition from any status)
```

| Status | Description | Progress |
|--------|-------------|----------|
| CREATED | Shipment registered, awaiting pickup | 10% |
| IN_TRANSIT | Shipment is in transit to destination | 55% |
| OUT_FOR_DELIVERY | Shipment is out for final delivery | 80% |
| DELIVERED | Shipment delivered successfully | 100% |
| CANCELLED | Shipment was cancelled | 0% |

### User Roles

- **USER**: Can create shipments, view own shipments, track by tracking number
- **ADMIN**: Can view all shipments, update statuses, add tracking events, view analytics, verify proof of delivery, manage delivery operator accounts
- **SUPPORT_ASSISTANT**: Can view all shipments, update shipment details, answer support queries, view signatures / proof of delivery (view only)
- **DELIVERY_OPERATOR**: Can view all shipments, mark shipments OUT_FOR_DELIVERY, capture the recipient signature + photo of the delivered item + proof of delivery (marks the shipment DELIVERED)

### Key Flows

1. **Registration → Login**: User signs up, then logs in to receive JWT token
2. **Create Shipment**: User fills sender/receiver/address form → system generates unique tracking number (TRKxxxxxx)
3. **Track Shipment**: Anyone with a tracking number can look up shipment status and event timeline
4. **Admin Status Update**: Admin changes shipment status → tracking event is recorded automatically
5. **Delivery & Proof of Delivery**: Delivery operator marks the shipment OUT_FOR_DELIVERY, delivers it, and captures the recipient signature + a photo of the delivered item + POD (shipment becomes DELIVERED, POD status PENDING)
6. **POD Verification**: Admin reviews the item image and the digital signature in the Proof of Delivery tab and manually verifies or rejects it
7. **Dashboard Analytics**: Admin sees aggregated stats (total, in-transit, delivered, pending)
