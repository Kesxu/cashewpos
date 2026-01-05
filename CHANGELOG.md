# Changelog

All notable changes to CashewPOS will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-01-05

### Added
- 🎉 Initial release of CashewPOS
- 💰 Complete Point of Sale system with cart management
- 🍕 Dynamic menu system with categories and search
- 📊 Sales history with detailed analytics
- 📅 Beautiful custom calendar component for date selection
- 🏪 Kitchen Display System (KDS) with real-time updates
- 📦 Automatic monthly archive system with Excel export
- ⚙️ Menu editor in Settings tab
- 🎨 Modern UI with dark mode support
- 📱 Fully responsive design
- 🔄 Real-time order sync via WebSocket
- 💾 IndexedDB for local menu storage
- 🎯 Table management system
- 💳 Discount system (percentage and fixed amount)
- 🧾 Serial receipt ID generation (date-based)
- 📈 Dashboard with sales statistics
- 🌐 Vercel deployment configuration

### Features in Detail

#### POS System
- Add items to cart with quantity controls
- Size selection for items (R/M/L)
- Apply discounts (percentage or fixed)
- Table or takeaway orders
- Send KOT to kitchen
- Settle bill and generate receipt

#### Menu Management
- Edit existing menu items
- Add new categories and items
- Update prices, stock, and item types
- Support for single price or size-based pricing
- Real-time sync with POS

#### Sales Analytics
- View sales history by date
- Custom calendar date picker
- Order details modal
- Revenue tracking
- Transaction count

#### Archive System
- Automatic end-of-month archiving
- Manual archive trigger
- Excel export with two sheets:
  - Sales History (detailed transactions)
  - Summary (statistics and totals)
- Auto-clear after archive

#### Kitchen Display
- Real-time order updates
- Status management (New → In Progress → Completed)
- Time tracking for orders
- Filter by status
- Connection status indicator

#### UI/UX
- Orange accent color theme
- Smooth animations and transitions
- Hover effects and micro-interactions
- Icon system for categories
- Responsive layout
- Dark mode support

### Technical
- React 19.2 with Vite 7.2
- Zustand for state management
- React Router for navigation
- Tailwind CSS 4.1 for styling
- Socket.IO for real-time communication
- Supabase for database (optional)
- XLSX for Excel export
- IndexedDB for local storage

### Currency
- Changed from $ to ₹ (Indian Rupee)
- Applied across all components

### Icons
- Pizza → Pizza icon
- Burgers → Beef icon
- Sandwich → Sandwich icon
- Pasta → Utensils icon
- Garlic Bread → Croissant icon
- Fries → Flame icon
- Wrap → Scroll icon
- Chinese → Soup icon
- Momos → Disc icon
- Shakes → IceCream icon
- Mojito → GlassWater icon
- Coffee → Coffee icon
- Combos → Package icon

## [Unreleased]

### Planned Features
- Multi-language support
- Receipt printer integration
- Customer management
- Loyalty program
- Enhanced analytics dashboard
- Mobile app (React Native)
- Multi-location support
- Staff management
- Inventory alerts
- Payment gateway integration
- Email notifications
- SMS integration
- Barcode scanning
- QR code ordering
- Online ordering integration

### Known Issues
- None reported yet

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for details on how to contribute.

## Support

For support, email support@cashewpos.com or open an issue on GitHub.

---

**Legend:**
- 🎉 New Feature
- 🐛 Bug Fix
- 🔧 Improvement
- 📝 Documentation
- 🔒 Security
- ⚠️ Deprecated
- 🗑️ Removed
