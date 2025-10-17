# 🪶 Blogging App — Vue 3 + Vite + Tailwind CSS

Welcome to **Blogging App**, a simple yet powerful project to help you **learn Vue.js** by building a real-world application.  
This project is created using **Vue 3**, **Vite**, and **Tailwind CSS** — modern tools that make development fast, efficient, and enjoyable.  

---

## 🚀 Overview

This app includes:
- A clean **Home page**
- An **About page**
- A **Contact page**
- A reusable **Navbar** and **Footer**
- Fully configured **Tailwind CSS**
- Routing setup using **Vue Router**

It’s perfect for beginners learning Vue concepts such as:
- Components
- Props & Events
- Routing
- Tailwind integration
- Folder structure organization

---

## 🧰 Tech Stack

| Technology | Purpose |
|-------------|----------|
| [Vue 3](https://vuejs.org/) | Frontend framework |
| [Vite](https://vitejs.dev/) | Development & build tool |
| [Tailwind CSS](https://tailwindcss.com/) | Utility-first CSS framework |
| [PostCSS + Autoprefixer](https://postcss.org/) | CSS processing |
| [Vue Router](https://router.vuejs.org/) | Page routing and navigation |

---

## ⚙️ Project Setup

### 1️⃣ Clone this repository

```bash
git clone https://github.com/your-username/blogging-vue-app.git
cd blogging-vue-app

2️⃣ Install dependencies
bash
Copy code
npm install

3️⃣ Setup Tailwind CSS (already configured)
Make sure your tailwind.config.js file looks like this:

js
Copy code
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{vue,js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}

4️⃣ Run the development server
bash
Copy code
npm run dev
This starts the app at 👉 http://localhost:5173

📂 Folder Structure
php
Copy code
BLOGGING/
│
├─ src/
│   ├─ assets/           # Static assets like images
│   ├─ components/       # Reusable components (Navbar, Footer)
│   │   ├─ Navbar.vue
│   │   └─ Footer.vue
│   ├─ views/            # Page components
│   │   ├─ Home.vue
│   │   ├─ About.vue
│   │   └─ Contact.vue
│   ├─ router/           # Vue Router setup
│   │   └─ index.js
│   ├─ App.vue           # Root component
│   ├─ main.js           # Entry file
│   └─ global.css        # Tailwind directives & global styles
│
├─ index.html
├─ tailwind.config.js
├─ package.json
└─ vite.config.js
