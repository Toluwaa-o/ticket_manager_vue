# Ticket Management App

A simple ticket management web app built with **Vue 3** and **Tailwind CSS**.
It includes pages for landing, login, signup, dashboard, and ticket management, with a smooth toast notification system.

---

## Features

* Beautiful UI built with **Tailwind CSS**
* Mock authentication with localStorage
* Multiple pages:

  * Landing Page
  * Login Page
  * Signup Page
  * Dashboard
  * Ticket Management
* Toast notifications for user feedback
* Simple navigation between pages

---

## Tech Stack

* **Vue 3** (Vite)
* **Tailwind CSS**

---

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Toluwaa-o/ticket_manager_vue.git
   cd ticket-manager-vue
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the app in your browser at:

   ```
   http://localhost:5173
   ```

---

## Folder Structure

```
src/
│
├── components/
│   ├── Toast.vue
│   ├── LandingPage.vue
│   ├── LoginPage.vue
│   ├── SignupPage.vue
│   ├── Dashboard.vue
│   └── TicketManagement.vue
│
├── App.vue
└── main.js
```

---

## How It Works

* Users can log in or sign up (simulated authentication).
* Successful login stores a mock token in `localStorage`.
* Navigation between pages is handled using a reactive state (`currentPage`).
* Toast messages appear for 3 seconds to confirm actions.

---

## Scripts

| Command           | Description              |
| ----------------- | ------------------------ |
| `npm run dev`     | Start development server |
| `npm run build`   | Build for production     |
| `npm run preview` | Preview production build |

---

## Preview

```
Landing → Login → Dashboard → Ticket Management
```