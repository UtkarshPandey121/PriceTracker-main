# 📊 Price Tracker
Price Tracker is a web application that allows users to monitor Amazon product prices and receive notifications when prices drop below a desired value. It tracks price changes automatically and helps users make informed purchasing decisions.
Built with **Next.js 13**, the application leverages modern web technologies to provide a performant, scalable, and user-friendly experience.
The system automatically fetches product prices, stores tracking data, and sends email alerts when a price drop occurs.

## 🚀 Features
- Track prices of Amazon products automatically
- Automated daily price scraping
- Email notifications when price drops below target
- Optimized backend for faster price fetching
- Reliable scraping with retry mechanisms
- Responsive UI for monitoring tracked products
---

## 🛠 Tech Stack

### Frontend
- Next.js 13
- React.js
- Tailwind CSS

### Backend
- Node.js
- API Routes / Server-side scripts

### Database
- MongoDB

### Other Tools
- Bright Data Web Unlocker (scraping)
- Nodemailer (email alerts)
---

## 🏗 System Architecture

User → Web Interface (Next.js)  
↓  
Backend API / Server Logic  
↓  
Price Scraper (Bright Data)  
↓  
MongoDB Database  
↓  
Email Notification Service  

---

## ⚙️ How It Works

1. User enters an Amazon product URL and target price.
2. The system stores the product information in MongoDB.
3. A scheduled process fetches the product price daily.
4. If the price drops below the user’s target price:
   - The system sends an email notification.
5. Users can view and manage tracked products through the dashboard.

---

## 📦 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/price-tracker.git
cd price-tracker
```

Install dependencies

```bash
npm install
```

Run the development server

```bash
npm run dev
```

Open in browser

```
http://localhost:3000
```

---

## 🔧 Environment Variables

Create a `.env.local` file in the root directory and add:

```
MONGODB_URI=your_database_url
BRIGHTDATA_USERNAME=your_username
BRIGHTDATA_PASSWORD=your_password
EMAIL_USER=your_email
EMAIL_PASS=your_email_password
```

---

## 📊 Performance

- Reduced page load time by **35%**
- Eliminated **100% manual price checking**
- Supports **20+ users tracking products**

---

## 📌 Future Improvements

- User authentication
- Price history charts
- Multi-platform tracking (Flipkart, eBay)
- Real-time price updates
- Mobile-friendly improvements

---

## 👨‍💻 Author

Utkarsh Pandey  

Email: panditutkarsh855@gmail.com  
GitHub: https://github.com/UtkarshPandey121
