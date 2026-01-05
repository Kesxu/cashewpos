# Archive Feature Documentation

## Overview
Automatic monthly transaction history archiving system with Excel export and user-configurable settings.

## Features Implemented

### 1. Archive Settings Page
- New "Archive Settings" navigation item in the sidebar
- Accessible from the main navigation menu

### 2. Automatic Monthly Archiving
- **Auto-Archive Toggle**: Enable/disable automatic archiving
- **Last Day Detection**: Automatically detects the last day of each month
- **Hourly Check**: System checks every hour for end-of-month condition
- **One-Time Execution**: Archives only once per month (tracked via lastArchiveCheck)

### 3. Manual Archive
- **Archive to Excel Button**: Manually trigger archive at any time
- **Excel Format (.xlsx)**: Professional spreadsheet format with multiple sheets
- **Auto-Clear**: History is cleared from the app after successful archive

### 4. Excel File Structure
The exported Excel file contains two sheets:

**Sheet 1: Sales History**
- Invoice ID
- Date
- Time
- Table
- Items (detailed list)
- Subtotal
- Discount
- Total
- Summary row with totals at the bottom

**Sheet 2: Summary**
- Archive Date
- Month
- Total Transactions
- Total Revenue
- Total Discount
- Average Transaction Value

### 5. Dashboard Statistics
- Current Month display
- Pending Transactions count
- Total Revenue for current period

### 6. Settings Persistence
- Archive settings stored in localStorage
- Survives page refreshes and browser restarts
- Sales history also persisted in localStorage

## How It Works

1. **Automatic Mode**:
   - On the last day of each month at any hour
   - System checks if it's the last day (tomorrow is different month)
   - If auto-archive is enabled and not already done today
   - Downloads Excel file and clears history

2. **Manual Mode**:
   - Click "Archive to Excel" button
   - Immediately downloads current month's data as .xlsx
   - Clears history after successful download

3. **File Location**:
   - Files download to browser's default Downloads folder
   - Named as: `sales_history_Month_Year.xlsx`
   - Example: `sales_history_January_2026.xlsx`

## User Interface

### Archive Settings Page Includes:
- Auto-archive toggle switch
- Current month display
- Pending transactions counter
- Total revenue display
- Manual archive button with Excel icon
- Last archive check timestamp
- Excel format information panel
- "How It Works" information panel

## Technical Details

### Dependencies
- **xlsx**: SheetJS library for Excel file generation
- Supports .xlsx format (Excel 2007+)
- Client-side generation (no server required)

### State Management (Zustand)
- `salesHistory`: Array of transactions (persisted)
- `archiveSettings`: Configuration object (persisted)
  - `autoArchive`: boolean
  - `lastArchiveCheck`: ISO timestamp
- `clearSalesHistory()`: Clears all transactions
- `setArchiveSettings()`: Updates archive configuration

### Excel Features
- Multiple sheets (Sales History + Summary)
- Auto-sized columns for readability
- Formatted currency values
- Summary statistics
- Professional layout

### Browser Compatibility
- Excel download: All modern browsers
- File format: .xlsx (Excel 2007+)
- Compatible with Microsoft Excel, Google Sheets, LibreOffice

## Deployment
- Successfully deployed to Vercel
- Production URL: https://1-gray-theta-21.vercel.app
- All features working in production environment
- SPA routing configured with vercel.json

## Future Enhancements (Optional)
- Email archive to admin
- Cloud storage integration (Google Drive, Dropbox)
- Archive history viewer
- Multi-month archive comparison
- PDF export option
- Custom date range selection
