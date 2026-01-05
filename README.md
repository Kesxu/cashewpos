# CashewPOS - Modern Restaurant POS System

A beautiful, feature-rich Point of Sale system built with React, designed for restaurants and food businesses.

![CashewPOS](https://img.shields.io/badge/version-1.0.0-orange)
![React](https://img.shields.io/badge/React-19.2.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## 🌟 Features

### 💰 Point of Sale (POS)
- **Dynamic Menu System** - Categorized menu with search functionality
- **Size Variants** - Support for Regular, Medium, Large sizes
- **Real-time Cart** - Live order management with quantity controls
- **Smart Discounts** - Percentage or fixed amount discounts
- **Table Management** - Track orders by table or takeaway

### 🍕 Menu Management
- **Category Organization** - Pizza, Burgers, Beverages, and more
- **Icon System** - Visual category identification
- **Stock Tracking** - Monitor inventory levels
- **Price Management** - Single or size-based pricing
- **Easy Editing** - Intuitive interface for menu updates

### 📊 Sales Analytics
- **Sales History** - Detailed transaction records
- **Date Filtering** - Beautiful custom calendar picker
- **Order Details** - Complete breakdown of each sale
- **Revenue Tracking** - Real-time sales statistics
- **Export to Excel** - Monthly archive with summary sheets

### 🏪 Kitchen Display System (KDS)
- **Real-time Orders** - Live order updates via WebSocket
- **Status Management** - New → In Progress → Completed
- **Time Tracking** - Monitor order preparation time
- **Dual-Mode Operation** - Separate KDS view for kitchen staff

### 📦 Archive System
- **Automatic Archiving** - End-of-month transaction backup
- **Excel Export** - Professional spreadsheet format
- **Summary Reports** - Revenue, transactions, averages
- **Data Preservation** - Complete transaction history

### 🎨 Modern UI/UX
- **Dark Mode** - Full dark theme support
- **Responsive Design** - Works on desktop, tablet, and mobile
- **Smooth Animations** - Polished transitions and effects
- **Aesthetic Calendar** - Beautiful date picker component
- **Icon System** - Lucide React icons throughout

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/cashewpos.git
cd cashewpos
```

2. **Install dependencies**
```bash
npm install
```

3. **Install server dependencies**
```bash
cd server
npm install
cd ..
```

4. **Set up environment variables**
Create a `.env` file in the root directory:
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

5. **Start the development server**
```bash
# Terminal 1 - React App
npm run dev

# Terminal 2 - WebSocket Server
cd server
npm start
```

6. **Open your browser**
Navigate to `http://localhost:5173`

## 📁 Project Structure

```
cashewpos/
├── src/
│   ├── components/
│   │   ├── main/
│   │   │   ├── Archive.jsx       # Archive management
│   │   │   ├── Dashboard.jsx     # Analytics dashboard
│   │   │   ├── History.jsx       # Sales history
│   │   │   ├── Kitchen.jsx       # Kitchen display
│   │   │   ├── Navigation.jsx    # Sidebar & bottom nav
│   │   │   ├── OrderCart.jsx     # Shopping cart
│   │   │   ├── POS.jsx           # Point of sale
│   │   │   ├── Settings.jsx      # Menu editor
│   │   │   └── TableLayout.jsx   # Table management
│   │   ├── Calendar.jsx          # Custom calendar
│   │   ├── KOTCard.jsx           # Kitchen order ticket
│   │   └── ModeSelector.jsx      # App mode selection
│   ├── pages/
│   │   ├── KDS.jsx               # Kitchen display page
│   │   └── MainApp.jsx           # Main POS page
│   ├── store/
│   │   └── useStore.js           # Zustand state management
│   ├── data/
│   │   └── menu.js               # Default menu data
│   ├── lib/
│   │   └── supabase.js           # Supabase client
│   ├── constants/
│   │   └── navigation.js         # Navigation config
│   ├── App.jsx                   # Root component
│   ├── main.jsx                  # Entry point
│   └── index.css                 # Global styles
├── server/
│   └── index.js                  # WebSocket server
├── public/
│   ├── favicon.svg               # App icon
│   └── favicon.ico               # Fallback icon
├── package.json
├── vite.config.js
├── vercel.json                   # Vercel deployment config
└── README.md
```

## 🛠️ Tech Stack

### Frontend
- **React 19.2** - UI framework
- **Vite 7.2** - Build tool
- **Zustand 5.0** - State management
- **React Router 7.11** - Routing
- **Tailwind CSS 4.1** - Styling
- **Lucide React** - Icons
- **XLSX** - Excel export

### Backend
- **Node.js** - Runtime
- **Express** - Server framework
- **Socket.IO** - Real-time communication
- **Supabase** - Database & real-time sync

### Storage
- **IndexedDB** - Local menu storage
- **LocalStorage** - Settings & history

## 📱 Usage

### Main App Mode
1. Select **Main App** from the mode selector
2. Navigate to **Table Layout** to select a table
3. Go to **POS** to add items to the order
4. Apply discounts if needed
5. Click **Send KOT** to send to kitchen
6. Click **Settle Bill** to complete the transaction

### KDS Mode
1. Select **KDS Mode** from the mode selector
2. View incoming orders in real-time
3. Update order status (New → In Progress → Completed)
4. Filter orders by status

### Menu Management
1. Go to **Settings** tab
2. Edit existing items or add new ones
3. Adjust prices, stock, and categories
4. Click **Save Changes** to persist

### Archive Management
1. Go to **Archive Settings** tab
2. Enable/disable auto-archive
3. Click **Archive to Excel** for manual export
4. Archives are saved as `.xlsx` files

## 🎯 Key Features Explained

### Receipt ID Format
- Format: `YYYYMMDD-XXX`
- Example: `20260105-001`
- Resets daily with sequential numbering

### Discount System
- **Percentage**: Enter % value (e.g., 10 for 10%)
- **Fixed Amount**: Enter rupee value (e.g., 50 for ₹50)
- Applied before final total calculation

### Calendar Component
- Custom-built aesthetic calendar
- Month navigation with smooth animations
- Today's date highlighted
- Selected date with orange accent
- Click outside to close

### Excel Archive Format
**Sheet 1: Sales History**
- Invoice ID, Date, Time, Table
- Items with quantities
- Subtotal, Discount, Total
- Summary row with totals

**Sheet 2: Summary**
- Archive date and month
- Total transactions
- Total revenue and discount
- Average transaction value

## 🌐 Deployment

### Vercel (Recommended)
```bash
npm run build
npx vercel --prod
```

### Manual Deployment
1. Build the project: `npm run build`
2. Upload `dist` folder to your hosting
3. Configure SPA routing (see `vercel.json`)

## 🔧 Configuration

### Menu Data
Edit `src/data/menu.js` to customize your menu:
```javascript
export const menuData = {
  "Category Name": [
    {
      id: 1,
      name: "Item Name",
      type: "veg",
      stock: 50,
      price: 99,
      // OR for size-based pricing:
      sizePrices: { R: 99, M: 149, L: 199 }
    }
  ]
};
```

### Supabase Setup
1. Create a Supabase project
2. Create `kots` table with columns:
   - `id` (text, primary key)
   - `table_id` (text)
   - `table_name` (text)
   - `items` (jsonb)
   - `status` (text)
   - `created_at` (timestamp)
   - `updated_at` (timestamp)
3. Enable real-time for the `kots` table
4. Add credentials to `.env`

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Icons by [Lucide](https://lucide.dev/)
- UI inspiration from modern POS systems
- Built with ❤️ for the restaurant industry

## 📧 Support

For support, email support@cashewpos.com or open an issue on GitHub.

## 🗺️ Roadmap

- [ ] Multi-language support
- [ ] Receipt printer integration
- [ ] Customer management
- [ ] Loyalty program
- [ ] Analytics dashboard enhancements
- [ ] Mobile app (React Native)
- [ ] Multi-location support
- [ ] Staff management
- [ ] Inventory alerts
- [ ] Payment gateway integration

---

**Made with 🥜 by CashewPOS Team**
