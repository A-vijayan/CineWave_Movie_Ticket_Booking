# 🎬 CineWave Movie Ticket Booking Management Application

[![Pega Platform](https://img.shields.io/badge/Platform-Pega%20Infinity%20v8.x%2Fv25.x-blue)](https://academy.pega.com)
[![Status](https://img.shields.io/badge/Status-Completed-success)]()
[![Case Type](https://img.shields.io/badge/Case%20Type-TICK--XXXX-orange)]()

> Modernized Multi-Theatre Movie Ticket Booking & Tracking Application built for **CineWave Entertainment**, aligned with **Pega Platform™ Case Management & Data Modeling** best practices.

---

## 📌 Project Links for Mentor Review

- **GitHub Repository**: [https://github.com/your-username/cinewave-pega-movie-booking](https://github.com/your-username/cinewave-pega-movie-booking) *(Update with your repository URL)*
- **Live Demo Link**: [http://localhost:3000](http://localhost:3000) *(Or your deployed web app URL)*
- **Operator Access**: `author@uplus` | Password: `pega123!`

---

## 🌟 Key Features & Capabilities

### 1. 🎫 End-to-End Pega Case Lifecycle (`TICK-XXXX`)
- **Stage 1: Selection** — Browse movies, filter by city/theatre/genre, and pick dates/showtimes.
- **Stage 2: Seat Reservation** — Interactive cinema seat matrix with VIP ($22), Premium ($16), and Standard ($12) tiers + **10-minute hold concurrency lock**.
- **Stage 3: Customer Confirmation** — Contact validation, promo code deductions (`CINEWAVE20` for 20% off), and payment simulation.
- **Stage 4: Fulfillment & Issuance** — Automatic QR code generation and simulated email correspondence dispatch.
- **Stage 5: Resolution** — State transition to `Resolved-Completed`.
- **Alternate Stage: Cancellation & Refund** — Self-service ticket cancellation, inventory return, and status transition to `Resolved-Cancelled`.

### 2. 🔍 Real-Time Case Tracking Portal
- Instant case lookup by `TICK-XXXX` reference.
- Visual stage progress timeline with historical timestamps and case payload inspector.

### 3. 💼 Box Office Operator Workspace
- Filterable case queue with status badges (`Resolved-Completed`, `Resolved-Cancelled`).
- Showtime scheduling tool to dynamically add new show dates, auditoriums, and experiences (IMAX 3D, Dolby Atmos, 70mm Laser).

### 4. ⚡ Pega Architecture & Blueprint Visualizer
- Interactive visual Stage-and-Step flow explorer.
- Data Model entity explorer (`CineWave-Data-Movie`, `Showtime`, `Seat`, `Customer`, `Payment`).
- Data Pages reference table (`D_MovieList`, `D_TheatresByCity`, `D_Showtimes`, `D_SeatAvailability`, `D_BookingDetails`).
- Business Rules and Decision Tables matrix.

### 5. 📊 Executive Ticketing Analytics
- Live KPI cards: Total Revenue, Total Cases, Tickets Issued, Average Ticket Value.
- Dynamic revenue breakdown by movie title.
- Case lifecycle stage distribution.

---

## 📂 Project Structure

```
d:/Movie/
├── package.json                          # Project dependencies & scripts
├── server.js                             # Express REST API & Case Management server
├── data/
│   ├── movies.json                       # Movie catalog data
│   ├── theatres.json                     # Multi-city theatre complexes
│   ├── showtimes.json                    # Screen schedules & occupied seats
│   └── bookings.json                     # Pega case repository (TICK-XXXX)
├── public/
│   ├── index.html                        # Main multi-view web application
│   ├── css/
│   │   ├── style.css                     # Modern cinema theme & UI styles
│   │   └── seat-map.css                  # Seating matrix & ticket layout
│   └── js/
│       ├── app.js                        # Core application router & filters
│       ├── seat-selector.js              # Interactive seat grid & fare calculations
│       ├── booking-case.js               # Case lifecycle engine & QR ticket issuer
│       ├── staff-portal.js               # Staff queue & show scheduler
│       └── pega-inspector.js             # Visual Pega Blueprint & Data Model explorer
├── docs/
│   ├── EPICS_AND_STORIES.md              # 12 Epics & User Stories breakdown
│   ├── PEGA_IMPLEMENTATION_GUIDE.md      # Step-by-step Pega App Studio guide
│   ├── CASE_LIFECYCLE_SPEC.md            # Technical Case Lifecycle specification
│   ├── DATA_MODEL_SPEC.md                # Data classes and Data Pages (D_*) spec
│   └── SUBMISSION_REPORT.md              # Template for FirstName_LastName docx report
└── README.md                             # Project overview & evaluation instructions
```

---

## 🚀 How to Run Locally

### 1. Install Dependencies
```bash
npm install
```

### 2. Start the Application Server
```bash
npm start
```
*Or:*
```bash
node server.js
```

### 3. Open in Web Browser
Navigate to:
```
http://localhost:3000
```

---

## 🧪 Step-by-Step Verification Flow

1. **Book Tickets**:
   - On the homepage, select **Dune: Part Two** and click **Book Tickets**.
   - Choose **Today** and select **10:30 AM (IMAX 3D)** at **CineWave IMAX Grand**.
   - Click to select 2 **VIP Recliner** seats (e.g. `F1`, `F2`).
   - Notice the live price calculation and the **10:00** countdown timer.
   - Click **Next: Info**.
   - Enter your name (`Sarah Connor`), email (`sarah@example.com`), and phone (`555-0199`).
   - Type promo code `CINEWAVE20` and click **Apply** to see a 20% discount applied.
   - Click **Confirm & Pay**.
2. **Review E-Ticket & Notifications**:
   - View your newly resolved case (e.g., `TICK-1003`).
   - Inspect the Digital Ticket with dynamic QR Code.
   - Click **View Email Dispatch** to view the simulated correspondence email.
3. **Track Case**:
   - Click **Track Booking** in the top navigation.
   - Enter `TICK-1003` to view the full lifecycle timeline.
   - Test the **Cancel Booking & Release Seats** action.
4. **Staff Operator Workspace**:
   - Click **Staff Portal** to view the queue and see your booking update in real-time.
   - Click **Schedule New Show** to add a new movie timing.
5. **Inspect Pega Blueprint**:
   - Click **Pega Architecture** to explore the Case Lifecycle diagram, Data Model, Data Pages, and Business Rules.

---

## 📋 12 Epics Summary

| Epic | Description |
|---|---|
| **Epic 1** | Application Setup, Class Structure (`CineWave-Work-TicketBooking`), & Personas |
| **Epic 2** | Case Lifecycle Design (`TICK-` Case Type with 5 Primary Stages + 1 Alternate) |
| **Epic 3** | Data Modeling (`Movie`, `Theatre`, `Showtime`, `Seat`, `Customer`, `Payment`) |
| **Epic 4** | Data Pages Architecture (`D_MovieList`, `D_TheatresByCity`, `D_Showtimes`, etc.) |
| **Epic 5** | Responsive Customer Catalog & Multi-City Filtering |
| **Epic 6** | Tiered Seating Matrix (VIP, Premium, Standard) with Concurrency Indicators |
| **Epic 7** | Automated Business Logic, Tax (18% GST), Convenience Fee (10%), & Promo Codes |
| **Epic 8** | Concurrency Seat Hold SLA (10-minute automated timeout) |
| **Epic 9** | Box Office Operator Queue & Show Scheduler |
| **Epic 10** | Automated Customer Correspondence (Email & QR E-Ticket) |
| **Epic 11** | Real-Time Case Tracking & Self-Service Cancellation Flow |
| **Epic 12** | Executive Analytics Dashboard & Submission Documentation Package |

---

## 👨‍🏫 Submission & Mentor Evaluation Checklist

- [x] All 12 Epics & User Stories documented in [`docs/EPICS_AND_STORIES.md`](docs/EPICS_AND_STORIES.md).
- [x] Complete Pega App Studio guide in [`docs/PEGA_IMPLEMENTATION_GUIDE.md`](docs/PEGA_IMPLEMENTATION_GUIDE.md).
- [x] Submission document template prepared in [`docs/SUBMISSION_REPORT.md`](docs/SUBMISSION_REPORT.md).
- [x] Working full-stack application with real-time case management and simulation.
