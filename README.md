# Sales Dashboard - Data Analyst Portfolio Project

A comprehensive, interactive sales analytics dashboard built with React, TypeScript, Tailwind CSS, and Recharts.

![Dashboard Preview](https://img.shields.io/badge/React-19-blue?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue?style=flat-square&logo=typescript)
![Tailwind](https://img.shields.io/badge/Tailwind-4.1-blue?style=flat-square&logo=tailwindcss)

## 📁 Project Structure

```
sales-dashboard/
├── public/                 # Static assets
├── src/
│   ├── App.tsx            # Main dashboard component
│   ├── main.tsx           # Entry point
│   ├── index.css          # Global styles
│   └── utils/
│       └── cn.ts          # Utility functions
├── index.html             # HTML template
├── package.json           # Dependencies
├── tsconfig.json          # TypeScript config
├── vite.config.ts         # Vite configuration
└── README.md              # This file
```

## 🚀 Features

### Dashboard Overview
- **5 KPI Cards**: Revenue, Orders, Customers, AOV, Conversion Rate
- **Interactive Charts**: Revenue trends, category distribution, sales funnel
- **Dark/Light Mode**: Full theme support
- **Date Range Filtering**: 7, 30, 90, 365 days or custom range
- **Compare Mode**: Compare with previous period

### Transactions Page
- Advanced filtering (Category, Region, Status)
- Real-time search
- Pagination
- Export to CSV
- Transaction detail modal

### Products Page
- Product performance metrics
- Stock level indicators
- Customer ratings
- Growth tracking

### Analytics Page
- Orders vs Customers comparison
- Revenue trend analysis
- Customer segment radar chart

## 🛠️ Tech Stack

- **Frontend**: React 19 + TypeScript
- **Styling**: Tailwind CSS 4
- **Charts**: Recharts
- **Icons**: Lucide React
- **Build Tool**: Vite 7
- **Date Handling**: date-fns

## 📦 Installation

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

## 🔧 Development

```bash
# Start dev server
npm run dev

# Build
npm run build

# Preview production build
npm run preview
```

## 📊 Data Sources

The dashboard uses realistic mock data:
- 150+ transactions
- 8 products with stock levels
- 5 geographic regions
- 12 months of historical data

## 🎯 Use Cases

- Sales performance tracking
- E-commerce analytics
- Regional performance comparison
- Product performance analysis
- Customer behavior insights

## 📄 License

MIT License - Free for personal and commercial use.

---

Built for Data Analyst Portfolio showcasing React + Dashboard development skills.
