# SmartLPG - Complete LPG Agency Management System

A modern, professional landing page and comprehensive dashboard for SmartLPG – Automate Your LPG Agency.

## Features

### Landing Page
- 🎨 Modern, clean UI with fintech-inspired design
- 📱 Fully responsive (mobile, tablet, desktop)
- ⚡ Built with Next.js 14 (App Router)
- 🎯 Tailwind CSS for styling
- 🧩 Reusable component architecture
- ✨ Smooth animations and transitions

### Dashboard
- 📊 Complete dashboard with analytics and charts
- 📦 Order management system
- 👥 Customer database with analytics
- 📦 Inventory management with alerts
- 💰 Financial management with deep analytics
- ⚙️ Settings and configuration

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser
   - Landing page: http://localhost:3000
   - Dashboard: http://localhost:3000/dashboard

### Build for Production

```bash
npm run build
npm start
```

## Project Structure

```
├── app/
│   ├── layout.tsx              # Root layout
│   ├── page.tsx                # Landing page
│   ├── globals.css             # Global styles
│   └── dashboard/
│       ├── layout.tsx          # Dashboard layout with sidebar
│       ├── page.tsx            # Dashboard home
│       ├── orders/
│       │   └── page.tsx        # Orders management
│       ├── customers/
│       │   └── page.tsx        # Customer management
│       ├── inventory/
│       │   └── page.tsx        # Inventory management
│       ├── financial/
│       │   └── page.tsx        # Financial analytics
│       └── settings/
│           └── page.tsx        # Settings
├── components/
│   ├── sections/               # Landing page sections
│   │   ├── hero.tsx
│   │   ├── how-it-works.tsx
│   │   ├── before-after.tsx
│   │   ├── features.tsx
│   │   ├── why-need.tsx
│   │   ├── testimonials.tsx
│   │   └── footer.tsx
│   ├── layout/                 # Layout components
│   │   └── sidebar.tsx
│   └── ui/                     # Reusable UI components
│       ├── button.tsx
│       ├── card.tsx
│       ├── input.tsx
│       ├── label.tsx
│       ├── select.tsx
│       ├── table.tsx
│       └── dialog.tsx
├── lib/
│   └── utils.ts                # Utility functions
└── public/                     # Static assets
```

## Dashboard Pages

### 1. Dashboard (Home)
- Key metrics cards (Orders, Deliveries, Stock, Revenue)
- Monthly Revenue Trend (Line Chart)
- Daily Orders (Bar Chart)

### 2. Orders Page
- Complete orders table with all details
- Search functionality
- Status and type filters
- Pagination
- "Mark as Delivered" action
- Create New Order modal

### 3. Customers Page
- Customer list with details
- Search functionality
- Add/Edit/Delete customers
- Customer analytics with sparkline charts
- Order history per customer

### 4. Inventory Page
- Stock management for filled/empty cylinders
- Separate tracking for Domestic and Commercial
- Low stock alerts
- Refill schedule
- Update stock functionality

### 5. Financial Management Page
- Total revenue metrics
- Cash vs Credit breakdown
- Revenue by cylinder type
- Editable profit margin settings
- Multiple Chart.js charts:
  - Revenue Line Chart (12 months)
  - Order Types Pie Chart
  - Profit vs Cost Bar Chart
  - Revenue by Type Bar Chart
- Daily Income Table
- Credit Customers Table

### 6. Settings Page
- Agency Profile (Name, Owner, Address, Phone, Email)
- Staff Login Management (Add/Edit/Delete)
- Cylinder Pricing (Domestic, Commercial)
- Notification Settings (Email, SMS, Alerts)

## Tech Stack

- **Next.js 14** - React framework with App Router
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS framework
- **Chart.js** - Financial analytics charts
- **Lucide React** - Icon library
- **date-fns** - Date formatting

## Key Features

### Responsive Design
- Mobile-first approach
- Sidebar navigation with mobile menu
- Responsive tables and cards
- Touch-friendly interactions

### Charts & Analytics
- Chart.js integration for all financial charts
- Real-time data visualization
- Multiple chart types (Line, Bar, Pie)
- Sparkline charts for customer analytics

### Data Management
- Search and filter functionality
- Pagination for large datasets
- CRUD operations (Create, Read, Update, Delete)
- Modal dialogs for forms

## Customization

- **Colors**: Edit `tailwind.config.js` and CSS variables in `app/globals.css`
- **Content**: Update text in component files
- **Styling**: Modify Tailwind classes directly in components
- **Charts**: Customize Chart.js options in page components

## Development Notes

- All dashboard pages use mock data for demonstration
- Replace mock data with actual API calls in production
- Chart.js is configured globally in each page component
- Sidebar navigation is responsive with mobile menu
- All forms and modals are functional but need backend integration

## License

This project is private and proprietary.
