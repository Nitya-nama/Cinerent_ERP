# Cinerent ERP — Film & Equipment Rental Management System

**Cinerent ERP** is a full-stack Enterprise Resource Planning (ERP) web application designed to manage cinema equipment rentals, bookings, projects, invoicing, online payments, and analytics—complete with role-based access control for **Admin**, **Staff**, and **Clients**.

---

## Features
- **Role-Based Access Control (RBAC)**: Dedicated dashboards and protected routes for Admins, Staff, and Customers (`DashboardRouter.js`, `ProtectedRoute.js`, `auth_middleware.py`, `jwt_handler.py`).
- **Equipment & Calendar Management**: Full equipment catalogue (`Equipment.js`) with availability tracking via `EquipmentCalendar.js`.
- **Bookings & Projects**: End-to-end booking creation, customer booking history, staff booking queues, and project tracking (`CreateBooking.js`, `Bookings.js`, `CustomerBookings.js`, `StaffBookings.js`, `Projects.js`).
- **Payments & Invoicing**: Integrated **Razorpay** payment flow (`razorpay.js`, `payment_routes.py`) and invoice generation (`Invoice_temp.js`, `invoice_routes.py`).
- **Analytics Dashboard**: Dedicated reporting views and KPI stat cards (`Analytics.js`, `StatCard.js`, `analytics_routes.py`).

---

## Tech Stack
- **Frontend**: React, Tailwind CSS, PostCSS, Vercel (`vercel.json`)
- **Backend**: Python, Flask-style modular API (`app.py`, `wsgi.py`), JWT Authentication
- **Payments**: Razorpay

---

## Project Structure
```text
Cinerent_ERP-main/
├── client/
│   ├── public/
│   ├── src/
│   │   ├── api/            # API client (api.js)
│   │   ├── components/     # ProtectedRoute, StatCard
│   │   ├── layout/         # MainLayout, Navbar, Sidebar
│   │   ├── pages/          # Dashboards, Bookings, Equipment, Analytics, Invoice, Auth
│   │   └── utils/          # razorpay.js
│   ├── package.json
│   ├── tailwind.config.js
│   └── vercel.json
└── server/
    ├── config/             # db.py, jwt_handler.py
    ├── middleware/         # auth_middleware.py
    ├── routes/             # analytics, auth, booking, dashboard, equipment, invoice, payment, project
    ├── services/           # booking_service.py, equipment_service.py
    ├── app.py
    ├── requirements.txt
    └── wsgi.py
```

---

## Getting Started

### 1. Clone the Repository
```bash
git clone <your-cinerent-erp-repo-url>
cd Cinerent_ERP
```

### 2. Backend Setup
```bash
cd server
pip install -r requirements.txt
# Configure database and JWT environment variables before starting
python app.py
```

### 3. Frontend Setup
```bash
cd ../client
npm install
npm start
```

---

## Deployment
- **Frontend**: Configured for Vercel via `client/vercel.json`.
- **Backend**: WSGI entry point provided at `server/wsgi.py`.

---

## Author
**Nitya Phaneesh Chandra Nama** — [GitHub](https://github.com/Nitya-nama) · [LinkedIn](https://www.linkedin.com/in/nitya-nama) · [Portfolio](https://nitya-nama.github.io/Portfolio/)
