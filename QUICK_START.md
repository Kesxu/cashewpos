# CashewPOS - Quick Start Guide

Get up and running with CashewPOS in 5 minutes!

## 🚀 Installation

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/cashewpos.git
cd cashewpos

# 2. Install dependencies
npm install

# 3. Install server dependencies
cd server
npm install
cd ..

# 4. Start development servers
npm run dev          # Terminal 1 - React app
cd server && npm start  # Terminal 2 - WebSocket server
```

## 🎯 First Steps

### 1. Select Mode
- Open `http://localhost:5173`
- Choose **Main App** for POS system
- Choose **KDS Mode** for kitchen display

### 2. Create Your First Order
1. Go to **Table Layout**
2. Click on a table (e.g., Table 01)
3. Navigate to **POS**
4. Search or browse menu items
5. Click items to add to cart
6. Adjust quantities with +/- buttons
7. Click **Send KOT** to send to kitchen
8. Click **Settle Bill** to complete

### 3. Customize Your Menu
1. Go to **Settings** tab
2. Edit item names, prices, stock
3. Add new items with **Add Item** button
4. Add new categories with **Add Category**
5. Click **Save Changes**

### 4. View Sales History
1. Go to **History** tab
2. Click calendar icon to select date
3. Click any transaction to see details
4. View revenue and order count

### 5. Archive Transactions
1. Go to **Archive Settings** tab
2. Enable **Auto Archive** toggle
3. Or click **Archive to Excel** for manual export
4. Files saved as `sales_history_Month_Year.xlsx`

## 📋 Common Tasks

### Add a New Menu Item
```
Settings → Select Category → Add Item → 
Enter Name, Price, Stock → Save Changes
```

### Apply Discount
```
POS → Add items to cart → 
Click discount button → Choose % or Fixed → 
Enter amount → Apply
```

### View Order Details
```
History → Click on any transaction row → 
View complete breakdown
```

### Change Date Filter
```
History → Click calendar button → 
Select date from calendar
```

### Export Monthly Data
```
Archive Settings → Archive to Excel → 
File downloads automatically
```

## 🔧 Configuration

### Update Menu Data
Edit `src/data/menu.js`:
```javascript
export const menuData = {
  "Your Category": [
    {
      id: 1,
      name: "Item Name",
      type: "veg",
      stock: 50,
      price: 99
    }
  ]
};
```

### Environment Variables
Create `.env` file:
```env
VITE_SUPABASE_URL=your_url
VITE_SUPABASE_ANON_KEY=your_key
```

## 🎨 Customization

### Change Theme Colors
Edit `src/index.css`:
```css
/* Change orange accent to your color */
.bg-orange-500 { background: #your-color; }
.text-orange-500 { color: #your-color; }
```

### Change App Name
1. `index.html` - Update `<title>`
2. `src/components/main/Navigation.jsx` - Update sidebar name
3. `src/components/ModeSelector.jsx` - Update main title

## 📱 Keyboard Shortcuts

- `Ctrl/Cmd + K` - Focus search (coming soon)
- `Esc` - Close modals
- `Tab` - Navigate form fields

## 🐛 Troubleshooting

### Port Already in Use
```bash
# Change port in vite.config.js
export default defineConfig({
  server: { port: 3000 }
})
```

### WebSocket Not Connecting
1. Check server is running on port 3001
2. Verify no firewall blocking
3. Check browser console for errors

### Menu Not Updating
1. Go to Settings
2. Make changes
3. Click **Save Changes** button
4. Refresh POS page

### Dark Mode Issues
- Check system theme settings
- Toggle in browser DevTools
- Clear browser cache

## 📚 Learn More

- [Full Documentation](README.md)
- [Contributing Guide](CONTRIBUTING.md)
- [GitHub Setup](GITHUB_SETUP.md)
- [Changelog](CHANGELOG.md)

## 💡 Tips

1. **Use Table Layout** - Always select a table before adding items
2. **Save Often** - Click Save Changes after editing menu
3. **Archive Monthly** - Enable auto-archive to prevent data loss
4. **Test KDS** - Open in two tabs to see real-time sync
5. **Mobile Friendly** - Works great on tablets for waiters

## 🆘 Need Help?

- 📧 Email: support@cashewpos.com
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/cashewpos/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/yourusername/cashewpos/discussions)

---

**Happy Selling! 🥜**
