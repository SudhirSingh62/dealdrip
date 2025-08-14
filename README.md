# 🧠 DealDrip: Ecommerce Price Tracking Application

## 💼 DealDrip: Track Prices, Never Miss a Deal

**DealDrip** is a full stack, web scraping-based ecommerce tracker that helps users monitor product prices and stock availability. It sends email alerts when products drop in price or are back in stock, enabling informed purchasing decisions.  

With a clean UI and automated backend logic, DealDrip empowers users to **track products efficiently** while giving learners a tutorial-friendly experience in **Next.js, MongoDB, and web scraping**.

## 🚀 Live Link

🔗 [Visit DealDrip](https://dealdrip.vercel.app/)

> Note: Initial load might take a few seconds on free hosting.

---

## 📂 Project Structure
```
DealDrip/
├── app/                     # Next.js pages and routing
│   ├── api/cron/route.ts    # Cron job endpoint for automated scraping
│   ├── products/[id]/page.tsx  # Individual product detail page
│   ├── layout.tsx           # Main app layout
│   └── page.tsx             # Home page
├── components/              # Reusable UI components
│   ├── HeroCarousel.tsx
│   ├── Modal.tsx
│   ├── Navbar.tsx
│   ├── PriceInfoCard.tsx
│   ├── ProductCard.tsx
│   └── Searchbar.tsx
├── lib/                     # Backend logic and utilities
│   ├── actions/             # Scraping and data actions
│   ├── models/              # Mongoose models
│   ├── nodemailer/          # Email notification logic
│   ├── scraper/             # Web scraping logic
│   ├── mongoose.ts          # MongoDB connection
│   └── utils.ts             # Helper functions
├── public/                  # Static assets (images, favicon)
├── types/                   # TypeScript type declarations
├── globals.css              # Global styles
├── next.config.js           # Next.js configuration
├── package.json             # Dependencies and scripts
└── .gitignore               # Files/folders to ignore in Git

```

---

## 🚀 Features

- 🏷️ **Product Scraping:** Input Amazon links to fetch product details  
- 💰 **Price Tracking:** Receive email alerts for price drops  
- 📦 **Stock Notifications:** Alerts when products are back in stock  
- 🗂️ **Scraped Projects:** View all tracked products with details  
- 📧 **Email Notifications:** Automated alerts using Nodemailer  
- ⏱️ **Automated Cron Jobs:** Periodic scraping keeps data up-to-date  
- 🎨 **Responsive Design:** Built with Tailwind CSS for mobile & desktop  
- 🧩 **Clean & Reusable Code:** Modular architecture for learning & scalability  

---

## 🛠️ Tech Stack

### Frontend
- ⚛️ **Next.js** – React framework for SSR and SPA features  
- 🎨 **Tailwind CSS** – Utility-first styling  
- 🧭 **Headless UI** – Accessible UI components  

### Backend / Automation
- 🌐 **Bright Data** – Proxy/web scraping tool  
- 🍵 **Cheerio** – HTML parsing for scraping  
- 📧 **Nodemailer** – Email notifications  
- ⏰ **node-cron** – Automated scheduled tasks  
- 💾 **MongoDB** – Database to store scraped data  

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/SudhirSingh62">Sudhir Singh</a> · 
  <a href="https://www.linkedin.com/in/sudhir-singh-840603250/">LinkedIn</a>
</p>

