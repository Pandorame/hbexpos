# hbexpos

# HBEC - Happy Boon Express Courier

**Happy Boon Express Courier** is a Courier, Logistics, Delivery, and POS system with complete parcel management, tracking, COD (Cash on Delivery) handling, profit-sharing calculations, and data entry features.

---

## 📦 Overview
HBEC is designed as a **full-stack system** containing:

- **User Interface** (Parcel booking, tracking, history)
- **Admin Interface** (Operations management, reports, COD reconciliation)
- **Parcel Management & Tracking** (status history, QR/barcode)
- **Cash on Delivery** flow (collection, settlement, reconciliation)
- **Profit & Sharing calculations** (commission, fees, payouts)
- **Data Entry & Bulk Upload** (CSV imports, manual entry)

---

## 🚀 Features

### 1. User Interface
- Register / Login with OTP
- Create & manage shipments
- Track parcels by tracking code
- View shipment history
- Receive delivery notifications

### 2. Admin Interface
- Real-time dashboard & KPIs
- Parcel status management
- Rider & branch management
- COD settlement & reconciliation
- Profit & commission tracking
- Reports & CSV export

### 3. Parcel Management
- Multiple delivery statuses:
  - `Created → Picked → In Transit → Out for Delivery → Delivered / Returned / Canceled`
- Tracking history with timestamps
- Barcode / QR code generation

### 4. Cash on Delivery Flow
- Record COD amount at booking
- Rider updates on collection
- Photo proof & signature capture
- Settlement cycles (daily/weekly)
- Automated discrepancy detection

### 5. Profit & Sharing
- Commission per partner/service type
- Fee calculation (weight, size, COD handling, insurance)
- Auto-generated payout reports

### 6. Data Entry
- Manual entry for customer service
- Bulk CSV uploads with mapping
- Import preview before saving

---

## 🛠 Suggested Tech Stack

**Backend:**
- Laravel (PHP) or Node.js (Express)
- MySQL / PostgreSQL
- Redis for queues & caching

**Frontend:**
- React + Tailwind CSS
- Laravel Blade + Livewire (optional)

**Other:**
- S3-compatible storage for images
- Twilio/local SMS gateway for notifications
- Google Maps / OpenStreetMap for geo features

---

## 📂 Database Structure (Key Tables)

| Table             | Description |
|-------------------|-------------|
| `users`           | All system users (admins, riders, customers) |
| `branches`        | Branch and hub info |
| `riders`          | Rider profiles linked to users |
| `parcels`         | Main shipment records |
| `parcel_events`   | Tracking history & logs |
| `cod_transactions`| COD amounts, proof, reconciliation |
| `services_pricing`| Pricing rules per service |
| `commissions`     | Commission/fee configuration |
| `payouts`         | Partner/seller payout records |
| `audits`          | User activity logs |

---

## 🔗 API Endpoints (Sample)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | `/api/auth/register` | Register new user |
| POST   | `/api/auth/login`    | Login via phone OTP |
| POST   | `/api/parcels`       | Create new shipment |
| GET    | `/api/parcels/:tracking_code` | Track parcel |
| PUT    | `/api/parcels/:id/status` | Update shipment status |
| POST   | `/api/parcels/bulk-upload` | Upload CSV shipments |
| GET    | `/api/admin/cod/pending` | List COD to reconcile |
| POST   | `/api/admin/settlements/payout` | Generate payout |

---

## 💰 Profit Calculation Formula


---

## 📊 Admin Dashboard KPIs
- Total shipments today
- COD pending amount
- Delivered % rate
- Revenue & commissions chart
- Rider performance
- Late shipment alerts

---

## 📅 Development Roadmap (MVP - 8 Weeks)

**Week 1–2:** Requirements, design, auth system, user/branch setup  
**Week 3–4:** Parcel booking, tracking API, basic admin UI  
**Week 5–6:** COD collection & settlement, rider flow  
**Week 7:** Pricing, commissions, payouts, reports  
**Week 8:** Testing, staging deploy, documentation

---

## 🔮 Future Enhancements
- Rider mobile app with offline mode
- Auto-routing & delivery optimization
- WhatsApp/SMS notifications
- Merchant API for bulk bookings
- Insurance & claims management
- POS terminal / QR payments at delivery

---

## 📜 License
This project is licensed under the MIT License.
