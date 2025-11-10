# 🌐 Frontend (Vue 3 + TypeScript + Pinia)

This is the **frontend admin panel** for the **NinjaTach Assessment Project**, built using **Vue 3**, **TypeScript**, **Pinia**, and **Vite**.
It connects with the **Laravel 11 Backend API** for authentication, client management, and admin dashboard features.

---

## 🚀 Tech Stack

- **Vue 3** with **Composition API**
- **TypeScript**
- **Pinia** (state management)
- **Vue Router**
- **Axios** for API calls
- **Vite** as the build tool
- **Tailwind CSS** for styling

---

## 📦 Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourname/ninjatach-frontend.git
cd ninjatach-frontend

2️⃣ Install Dependencies

npm install

⚙️ Environment Configuration

Create a .env file in the root of the project and add:

VITE_APP_URL=http://127.0.0.1:8000
VITE_API_BASE_URL=http://127.0.0.1:8000/api

🧠 Features Overview

| Feature                  | Description                                   |
| ------------------------ | --------------------------------------------- |
| 🔐 **Authentication**    | Register, login, logout using Laravel Sanctum |
| 👤 **Role-based access** | Admin-only pages like Client Management       |
| 📋 **Client Management** | List, create, edit, delete clients            |
| 🔄 **Pagination**        | Laravel `paginate()` integrated in Vue table  |
| ⚙️ **Pinia Store**       | Centralized auth and client state             |
| 🎨 **Tailwind UI**       | Clean, modern design system                   |

🧩 Scripts

| Command           | Description
| `npm run dev`     | Start local dev server ([http://127.0.0.1:5173]
| `npm run build`   | Build for production
| `npm run preview` | Preview built app locally
| `npm run lint`    | Run ESLint checks

🧩 Development Setup

1️⃣ Start backend first:

cd ../backend
php artisan serve

2️⃣ Then start frontend:

cd ../frontend
npm run dev

3️⃣ Open the app in your browser:

http://127.0.0.1:5173/


🔐 Authentication Flow
Vue app communicates with Laravel Sanctum like this:

GET /sanctum/csrf-cookie
→ Fetch CSRF token

POST /api/login or /api/register
→ Receive token

Store token in localStorage

Send token via Authorization: Bearer <token> header on subsequent API calls

🧩 Example .env setup

VITE_APP_URL=http://127.0.0.1:8000
VITE_API_BASE_URL=http://127.0.0.1:8000/api

🧩 Example Auth Flow

| Action        | Endpoint            | Method |
| ------------- | ------------------- | ------ |
| Register      | `/api/register`     | POST   |
| Login         | `/api/login`        | POST   |
| Logout        | `/api/logout`       | POST   |
| List Clients  | `/api/clients`      | GET    |
| Add Client    | `/api/clients`      | POST   |
| Edit Client   | `/api/clients/{id}` | PUT    |
| Delete Client | `/api/clients/{id}` | DELETE |

🧹 Linting & TypeScript

Run ESLint to check for code quality:

npm run lint
