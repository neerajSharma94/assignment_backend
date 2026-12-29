> **📦 This project has moved.** It now lives in the [hospital-management-system](https://github.com/neerajSharma94/hospital-management-system) monorepo (`apps/api`), rewritten in TypeScript with tests, CI and Docker. This repository is archived.

# 🏥 Hospital Management System: Backend API

A REST API for a hospital management system with **role-based access control**. Admins, hospital admins, doctors and nurses each get their own permissions for managing staff, patients and patient vitals.

Frontend: [assignment_frontend](https://github.com/neerajSharma94/assignment_frontend)

## ✨ Features

- 🔐 **JWT authentication** with bcrypt password hashing
- 👥 **Four roles** (`admin`, `hospital admin`, `doctor`, `nurse`) with protected routes
- 🧑‍⚕️ **Staff management**: hospital admins onboard doctors and nurses
- 🛏️ **Patient records**: nurses register patients and log vitals (e.g. heart rate)
- 📈 **Doctor view**: patient list and measurement history for each patient
- 📘 **Interactive API docs** with Swagger / OpenAPI 3 at `/api-docs`
- 🛡️ **Security and observability**: Helmet, CORS, Morgan request logging, central error middleware

## 🧰 Tech stack

Node.js · Express · MongoDB · Mongoose · JWT · bcrypt · Swagger (OpenAPI 3) · Helmet · Morgan

## 🗂️ Project structure

```
src/
├── app.js            # Express app, middleware, route mounting
├── server.js         # DB connection + server start
├── config/           # MongoDB + Swagger config
├── controllers/      # Business logic per role
├── middlewares/      # JWT auth, error handling
├── models/           # User, Patient, Measurement schemas
└── routes/           # auth, admin, staff, nurse, doctor
```

## 🔌 API overview

| Method | Endpoint | Role | Description |
|---|---|---|---|
| POST | `/api/login` | public | Log in and receive a JWT |
| GET | `/api/userInfo` | any | Current user profile |
| POST | `/api/admin/addHospitalAdmin` | admin | Create a hospital admin |
| POST / GET | `/api/staff` | hospital admin | Add / list doctors and nurses |
| POST | `/api/nurse/addPatient` | nurse | Register a patient |
| POST | `/api/nurse/addMeasurement` | nurse | Record patient vitals |
| GET | `/api/doctor/patients` | doctor | List patients |
| GET | `/api/doctor/patient/measurements/:patientId` | doctor | Patient vitals history |

Full request and response schemas are in Swagger at **`/api-docs`**.

## 🚀 Getting started

```bash
git clone https://github.com/neerajSharma94/assignment_backend.git
cd assignment_backend
npm install
```

Create a `.env` file:

```env
PORT=8000
MONGO_URI=mongodb://localhost:27017/hospital
JWT_SECRET=your_jwt_secret
```

Run it:

```bash
npm start
```

The API runs at `http://localhost:8000` and the docs at `http://localhost:8000/api-docs`.
