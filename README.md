<div align="center">

# Learning Management System

### Production-grade MERN LMS for course publishing, payments, subscriptions, and admin operations.

<p>
  <a href="https://lms.gravityscript.com">
    <img alt="Live Demo" src="https://img.shields.io/badge/Live-lms.gravityscript.com-0f172a?style=for-the-badge&logo=vercel&logoColor=white">
  </a>
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=0f172a">
  <img alt="Express" src="https://img.shields.io/badge/Express-4-111827?style=for-the-badge&logo=express&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white">
  <img alt="Razorpay" src="https://img.shields.io/badge/Payments-Razorpay-2563eb?style=for-the-badge">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge">
</p>

<p>
  <a href="#product-overview">Overview</a>
  &nbsp;&middot;&nbsp;
  <a href="#architecture">Architecture</a>
  &nbsp;&middot;&nbsp;
  <a href="#local-development">Local Setup</a>
  &nbsp;&middot;&nbsp;
  <a href="#api-reference">API</a>
  &nbsp;&middot;&nbsp;
  <a href="#deployment-notes">Deployment</a>
</p>

</div>

---

## Executive Summary

This is a full-stack Learning Management System for publishing, managing, purchasing, and consuming online courses. It combines a React learner/admin experience with an Express and MongoDB API, with production-facing integrations for Cloudinary media, Razorpay payments, SMTP email, JWT cookie auth, and subscription-gated course access.

| Dimension | Details |
| --- | --- |
| Product surface | Learner storefront, protected course player, admin dashboard, payment checkout, profile management |
| Backend style | Versioned REST API under `/api/v1` with controller, route, middleware, model layering |
| Frontend style | React SPA with route guards, Redux Toolkit async flows, Tailwind/DaisyUI UI layer |
| Persistence | MongoDB collections for users, courses, lectures, and payments |
| Integrations | Cloudinary, Razorpay, Nodemailer SMTP |
| Access model | JWT cookie auth, `USER` / `ADMIN` roles, active-subscription lecture gates |
| Hosted application | [https://lms.gravityscript.com](https://lms.gravityscript.com) |

## Project Highlights

| Strength | What It Shows |
| --- | --- |
| Real product flow | Visitors can discover courses, users can purchase access, subscribed learners can watch protected lectures, and admins can manage content. |
| Clean backend layering | Express routes delegate to controllers, controllers use models/services, and cross-cutting concerns live in middleware. |
| Production integrations | Payments, media, email, authentication, and persistence are all wired through external-ready providers. |
| Access control depth | The app separates public, authenticated, admin-only, and active-subscriber-only surfaces. |
| Recruiter-readable structure | The README documents not only how to run the app, but how the system is designed, operated, and extended. |

## Contents

<details open>
<summary><strong>Explore the documentation</strong></summary>

- [Product Overview](#product-overview)
- [Core Capabilities](#core-capabilities)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Environment Variables](#environment-variables)
- [Local Development](#local-development)
- [Available Scripts](#available-scripts)
- [API Reference](#api-reference)
- [Data Model](#data-model)
- [Authentication and Authorization](#authentication-and-authorization)
- [File Uploads and Media](#file-uploads-and-media)
- [Payments](#payments)
- [Testing and Quality Gates](#testing-and-quality-gates)
- [Deployment Notes](#deployment-notes)
- [Operational Runbook](#operational-runbook)
- [Engineering Notes](#engineering-notes)
- [License](#license)

</details>

## Product Overview

This LMS is designed around two primary user journeys:

1. Learners can register, log in, browse courses, purchase access, watch lectures, manage their profile, change passwords, and cancel access.
2. Administrators can create courses, update course metadata, upload thumbnails, add or remove lectures, view users and payment analytics, and manage course content from a protected dashboard.

The backend exposes a versioned REST API under `/api/v1`. The frontend is a Create React App client that communicates with the API through a centralized Axios instance and stores app state with Redux Toolkit.

### Experience Map

| User | Entry Point | Primary Outcome | Protected By |
| --- | --- | --- | --- |
| Visitor | Homepage, courses, about, contact | Explore the platform and discover courses | Public routes |
| Learner | Signup, login, checkout, profile | Purchase access and consume lectures | JWT cookie plus active subscription |
| Administrator | Admin dashboard, course forms, lecture upload | Manage catalog, lectures, stats, and payments | JWT cookie plus `ADMIN` role |

## Core Capabilities

### Learner Experience

| Capability | Implementation |
| --- | --- |
| Public discovery | Homepage, about page, contact page, and course catalog |
| Account onboarding | Signup with avatar upload and cookie-based login |
| Profile operations | Profile view, profile update, avatar replacement, password change |
| Recovery flow | Forgot password and reset password email workflow |
| Course purchase | Razorpay checkout with success and failure routes |
| Course consumption | Active-subscription access to protected lectures |

### Admin Experience

| Capability | Implementation |
| --- | --- |
| Admin console | Protected dashboard behind `ADMIN` role |
| Catalog management | Course creation and metadata updates |
| Media publishing | Cloudinary-backed thumbnails and lecture videos |
| Lecture operations | Add and remove lectures from courses |
| Reporting | User stats and Razorpay payment records |

### Platform Capabilities

| Capability | Implementation |
| --- | --- |
| API design | Versioned REST API with route/controller/model boundaries |
| Persistence | MongoDB via Mongoose models |
| Auth | JWT authentication stored in HTTP cookies |
| Authorization | Role-based and subscription-based route middleware |
| Observability | Morgan request logging and normalized error middleware |
| Integrations | Cloudinary, Razorpay, Nodemailer SMTP |
| Upload safety | Multer extension filtering and 50 MB size limit |

## Architecture

```mermaid
flowchart LR
  Browser[React Client] --> Axios[Axios Instance]
  Axios --> API[Express API /api/v1]
  API --> Auth[JWT Cookie Auth]
  API --> Mongo[(MongoDB)]
  API --> Cloudinary[Cloudinary Media]
  API --> Razorpay[Razorpay Payments]
  API --> SMTP[SMTP Email]

  subgraph Client
    Browser
    Redux[Redux Toolkit Slices]
    Router[React Router]
    Axios
    Browser --> Router
    Browser --> Redux
  end

  subgraph Backend
    API
    Auth
    Mongo
  end
```

### Runtime Flow

1. The React app renders routes through `react-router-dom`.
2. Pages dispatch Redux Toolkit async thunks for API operations.
3. `client/src/Helper/axiosInstance.js` sets the API base URL and enables credentials.
4. Express receives requests in `backend/app.js`.
5. Feature routes delegate to controllers.
6. Controllers use Mongoose models, Cloudinary, Razorpay, and SMTP utilities.
7. Errors are passed through `asyncHandler` and normalized by the error middleware.

## Technology Stack

### Frontend

| Area | Technology |
| --- | --- |
| Framework | React 18 |
| Routing | React Router DOM 6 |
| State | Redux Toolkit, React Redux |
| HTTP | Axios |
| Styling | Tailwind CSS, DaisyUI |
| Notifications | React Hot Toast |
| Charts | Chart.js, React Chart.js 2 |
| Icons | React Icons |
| Build Tool | React Scripts / Create React App |

### Backend

| Area | Technology |
| --- | --- |
| Runtime | Node.js |
| API Framework | Express 4 |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Tokens, Cookie Parser |
| Password Hashing | bcryptjs |
| Uploads | Multer |
| Media Storage | Cloudinary |
| Payments | Razorpay |
| Email | Nodemailer |
| Logging | Morgan |
| Configuration | dotenv |

## Repository Structure

```text
learning-management-system/
+-- backend/
|   +-- app.js
|   +-- server.js
|   +-- configs/
|   |   +-- dbConn.js
|   +-- controllers/
|   |   +-- course.controller.js
|   |   +-- miscellaneous.controller.js
|   |   +-- payment.controller.js
|   |   +-- user.controller.js
|   +-- middlewares/
|   |   +-- asyncHandler.middleware.js
|   |   +-- auth.middleware.js
|   |   +-- error.middleware.js
|   |   +-- multer.middleware.js
|   +-- models/
|   |   +-- course.model.js
|   |   +-- Payment.model.js
|   |   +-- user.model.js
|   +-- routes/
|   |   +-- course.routes.js
|   |   +-- miscellaneous.routes.js
|   |   +-- payment.routes.js
|   |   +-- user.routes.js
|   +-- utils/
|       +-- appError.js
|       +-- sendEmail.js
+-- client/
|   +-- public/
|   +-- src/
|   |   +-- Assets/
|   |   +-- Components/
|   |   +-- Helper/
|   |   |   +-- axiosInstance.js
|   |   +-- Layout/
|   |   +-- Pages/
|   |   +-- Redux/
|   |   +-- App.js
|   |   +-- index.css
|   |   +-- index.js
|   +-- package.json
|   +-- tailwind.config.js
+-- LICENSE
+-- README.md
```

## Prerequisites

- Node.js 16 or later.
- npm 8 or later.
- MongoDB running locally or a hosted MongoDB URI.
- Cloudinary account for avatars, thumbnails, and lectures.
- Razorpay account and API keys for payments.
- SMTP account for contact and password reset emails.

## Environment Variables

Create a `.env` file inside `backend/`.

```env
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000

MONGO_URI=mongodb://127.0.0.1:27017/lms

JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRY=7d

CLOUDINARY_CLOUD_NAME=replace_with_cloud_name
CLOUDINARY_API_KEY=replace_with_api_key
CLOUDINARY_API_SECRET=replace_with_api_secret

RAZORPAY_KEY_ID=replace_with_key_id
RAZORPAY_SECRET=replace_with_key_secret

SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=replace_with_smtp_username
SMTP_PASSWORD=replace_with_smtp_password
SMTP_FROM_EMAIL=no-reply@example.com
CONTACT_US_EMAIL=support@example.com
```

### Frontend API Base URL

The frontend currently uses a hardcoded API base URL in:

```text
client/src/Helper/axiosInstance.js
```

Default value:

```js
const BASE_URL = "http://localhost:5000/api/v1";
```

For production deployments, update this value or refactor it to read from a build-time environment variable such as `REACT_APP_API_URL`.

## Local Development

### 1. Clone and Enter the Project

```bash
git clone https://github.com/Shubham-Guptaji/learning-management-system.git
cd learning-management-system
```

### 2. Install Backend Dependencies

```bash
cd backend
npm install
```

### 3. Configure Backend Environment

Create `backend/.env` using the variables listed above.

For a local-only start, MongoDB can fall back to:

```text
mongodb://127.0.0.1:27017/lms
```

Cloudinary, Razorpay, and SMTP-backed flows still require real provider credentials.

### 4. Start the Backend

```bash
npm run dev
```

The API should start on:

```text
http://localhost:5000
```

Health check:

```text
GET http://localhost:5000/ping
```

Expected response:

```text
Pong
```

### 5. Install Frontend Dependencies

Open a second terminal:

```bash
cd client
npm install
```

### 6. Start the Frontend

```bash
npm start
```

The client should start on:

```text
http://localhost:3000
```

## Available Scripts

### Backend

Run from `backend/`.

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Express server with Nodemon |
| `npm start` | Start the Express server with Node |

### Frontend

Run from `client/`.

| Command | Purpose |
| --- | --- |
| `npm start` | Start the React development server |
| `npm run build` | Create a production build |
| `npm test` | Run React test runner |
| `npm run eject` | Eject CRA configuration |

## API Reference

Base URL:

```text
http://localhost:5000/api/v1
```

### System

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/ping` | Public | Server health check. This route is mounted outside `/api/v1`. |

### User

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/user/register` | Public | Register a user. Accepts multipart form data with optional `avatar`. |
| `POST` | `/user/login` | Public | Log in and set the JWT cookie. |
| `POST` | `/user/logout` | User | Clear the JWT cookie. |
| `GET` | `/user/me` | User | Fetch the current logged-in user. |
| `POST` | `/user/reset` | Public | Send a password reset email. |
| `POST` | `/user/reset/:resetToken` | Public | Reset password using email token. |
| `POST` | `/user/change-password` | User | Change password for the logged-in user. |
| `PUT` | `/user/update/:id` | User | Update profile data and optional avatar. |

### Courses

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/courses` | Public | Fetch all courses without lecture payloads. |
| `POST` | `/courses` | Admin | Create a course with optional `thumbnail` upload. |
| `DELETE` | `/courses?courseId=:courseId&lectureId=:lectureId` | Admin | Remove a lecture from a course. |
| `GET` | `/courses/:id` | Admin or active subscriber | Fetch lectures for a course. |
| `POST` | `/courses/:id` | Admin | Add a lecture video to a course. |
| `PUT` | `/courses/:id` | Admin | Update course metadata. |

### Payments

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/payments/subscribe` | User | Create a Razorpay order for course bundle access. |
| `POST` | `/payments/verify` | User | Verify Razorpay payment signature and activate subscription. |
| `POST` | `/payments/unsubscribe` | Active subscriber | Cancel subscription access in the app. |
| `GET` | `/payments/razorpay-key` | User | Return the Razorpay public key for checkout. |
| `GET` | `/payments` | Admin | Fetch payment records and monthly payment analytics. |

### Miscellaneous

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/contact` | Public | Send a contact form message by email. |
| `GET` | `/admin/stats/users` | Admin | Fetch user stats for dashboard reporting. |

## Data Model

### User

```text
fullName
email
password
subscription.id
subscription.status
avatar.public_id
avatar.secure_url
role: USER | ADMIN
forgotPasswordToken
forgotPasswordExpiry
createdAt
updatedAt
```

Key behavior:

- Passwords are hashed before save.
- JWTs include user id, role, and subscription data.
- Password reset tokens are hashed with SHA-256 before being stored.

### Course

```text
title
description
category
lectures[]
  title
  description
  lecture.public_id
  lecture.secure_url
thumbnail.public_id
thumbnail.secure_url
numberOfLectures
createdBy
createdAt
updatedAt
```

Key behavior:

- Course listing excludes full lecture data.
- Lecture uploads are stored in Cloudinary.
- `numberOfLectures` is derived from the lecture array length after lecture changes.

### Payment

```text
razorpay_payment_id
razorpay_subscription_id
razorpay_signature
createdAt
updatedAt
```

Key behavior:

- Payment records are created after Razorpay signature verification.
- User subscription status is set to `active` after verification.

## Authentication and Authorization

Authentication uses a JWT stored in a cookie named `token`.

### Auth Middleware

| Middleware | Responsibility |
| --- | --- |
| `isLoggedIn` | Validates the JWT cookie and attaches decoded user data to `req.user`. |
| `authorizeRoles(...roles)` | Restricts routes to specific roles such as `ADMIN`. |
| `authorizeSubscribers` | Allows admins or users with `subscription.status === "active"`. |

### Roles

| Role | Capabilities |
| --- | --- |
| `USER` | Browse courses, purchase access, view subscribed lectures, manage profile. |
| `ADMIN` | Manage courses and lectures, access dashboard stats, view payment records. |

## File Uploads and Media

Multer accepts the following file extensions:

```text
.jpg, .jpeg, .webp, .png, .mp4
```

Maximum upload size:

```text
50 MB
```

Upload destinations:

- Avatars: uploaded from signup and profile update flows.
- Course thumbnails: uploaded during course creation.
- Lecture videos: uploaded during lecture creation.

Cloudinary is used as the durable media store. Local Multer files are temporary upload artifacts.

## Payments

Razorpay is used for checkout and payment verification.

Current checkout behavior:

1. User requests the Razorpay key from `/payments/razorpay-key`.
2. User creates an order through `/payments/subscribe`.
3. Frontend opens Razorpay checkout.
4. Razorpay returns payment metadata to the frontend.
5. Frontend posts payment metadata to `/payments/verify`.
6. Backend validates the signature with `RAZORPAY_SECRET`.
7. Backend creates a payment record and marks the user subscription as `active`.

Current configured amount in the backend:

```text
49900 paise = INR 499
```

## Testing and Quality Gates

The project currently exposes the default Create React App test runner on the frontend. No custom backend test script is defined in `backend/package.json`.

Recommended checks before merging production changes:

```bash
cd client
npm test
npm run build
```

```bash
cd backend
npm start
```

Manual smoke checks:

- `GET /ping` returns `Pong`.
- User can register and log in.
- Protected `/user/me` works after login.
- Public `/courses` returns course data.
- Admin can create a course.
- Admin can upload a lecture.
- Non-subscribed users cannot access lecture content.
- Razorpay checkout can create and verify a payment.
- Password reset email is delivered.
- Contact form email is delivered.

## Deployment Notes

### Backend

Deploy the backend as a Node.js service with:

```bash
npm install
npm start
```

Required production settings:

- Set `NODE_ENV=production`.
- Set `FRONTEND_URL` to the deployed frontend origin.
- Use a production MongoDB URI.
- Configure Cloudinary credentials.
- Configure Razorpay live or test keys intentionally.
- Configure SMTP credentials.
- Ensure cookies work with the chosen domain and HTTPS setup.

### Frontend

Build the frontend from `client/`:

```bash
npm install
npm run build
```

The static build output is created in:

```text
client/build
```

Before building for production, ensure the API base URL in `client/src/Helper/axiosInstance.js` points to the deployed backend.

## Operational Runbook

### Server Does Not Start

Check:

- `backend/.env` exists.
- `MONGO_URI` is reachable.
- `PORT` is free.
- Cloudinary and Razorpay environment variables are present if startup reaches provider initialization.

### Frontend Cannot Call Backend

Check:

- Backend is running on the URL configured in `axiosInstance.js`.
- Backend `FRONTEND_URL` exactly matches the browser origin.
- CORS credentials are enabled.
- Browser requests include cookies.

### Login Works But Protected Routes Fail

Check:

- The `token` cookie is being set by the backend.
- `JWT_SECRET` is the same across server restarts.
- Browser is not blocking cookies due to domain, protocol, or same-site policy.

### Lecture Access Is Denied

Check:

- User role is `ADMIN`, or `subscription.status` is `active`.
- Payment verification completed successfully.
- User data was refreshed after checkout success.

### Uploads Fail

Check:

- File extension is one of `.jpg`, `.jpeg`, `.webp`, `.png`, `.mp4`.
- File size is under 50 MB.
- Cloudinary credentials are valid.
- Server has permission to create the local `uploads/` directory.

### Password Reset Email Does Not Arrive

Check:

- SMTP credentials are valid.
- `SMTP_FROM_EMAIL` is allowed by the SMTP provider.
- `FRONTEND_URL` is correct.
- Email provider did not classify the message as spam.

## Engineering Notes

- The frontend API URL is currently hardcoded. Moving it to `REACT_APP_API_URL` would make deployments safer.
- The backend route comments and implemented routes differ in a few places; prefer the route files as the source of truth.
- The course delete controller exists, but the current route configuration exposes `DELETE /courses` for lecture removal and does not wire `DELETE /courses/:id`.
- The frontend course delete thunk calls `DELETE courses/:id`; verify and align this before relying on course deletion in production.
- For Linux deployments, keep import filename casing consistent with actual files because Linux filesystems are case-sensitive.
- Do not commit real `.env` files or provider secrets.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
