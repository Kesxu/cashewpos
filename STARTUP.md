# CashewPOS Dual-Mode System - Startup Guide

## Quick Start

### 1. Start the WebSocket Server
```bash
cd server
npm start
```
Server will run on `http://localhost:3001`

### 2. Start the React App
```bash
# In a new terminal, from the root directory
npm run dev
```
App will run on `http://localhost:5173` or `http://localhost:5174`

### 3. Access the Application
Open your browser to the URL shown in the terminal (usually `http://localhost:5174`)

## Usage

### Mode Selection
- On first launch, you'll see two options:
  - **Main App**: Full POS system with order management, tables, sales history, menu editor
  - **KDS Mode**: Kitchen Display System with real-time order tracking

### Main App Features
- Dashboard with sales analytics
- Point of Sale (POS) with menu and cart
- Table Layout management
- Kitchen Display (local)
- Sales History
- Settings with Menu Management

### KDS Mode Features
- Real-time order display
- Filter tabs: Active Orders, Completed, All
- Status updates: New → In Progress → Completed
- Connection status indicator
- Time-since labels for each order

## Real-Time Sync

When you create an order in the Main App:
1. Click "Save Order" in the POS
2. A KOT (Kitchen Order Ticket) is created
3. The KOT is broadcast via WebSocket
4. KDS Mode (if open in another tab/device) receives it instantly

## Testing Dual-Mode

1. Open two browser tabs
2. Tab 1: Navigate to Main App (`/main`)
3. Tab 2: Navigate to KDS Mode (`/kds`)
4. In Tab 1: Create an order and click "Save Order"
5. In Tab 2: Watch the order appear in real-time!

## Development Commands

```bash
# Install dependencies
npm install

# Install server dependencies
cd server && npm install

# Run dev server (React app)
npm run dev

# Run WebSocket server
cd server && npm start

# Run both concurrently (if you add concurrently package)
npm install --save-dev concurrently
# Then add to package.json scripts:
# "dev:all": "concurrently \"npm run dev\" \"cd server && npm start\""
```

## Architecture

- **Frontend**: React + Vite + React Router + Zustand
- **Real-time**: Socket.IO (WebSocket)
- **Backend**: Node.js + Express + Socket.IO
- **State**: Zustand for global state management
- **Routing**: React Router for mode switching

## Ports

- React App: `5173` or `5174`
- WebSocket Server: `3001`

## Troubleshooting

**KDS shows "Offline"?**
- Make sure the WebSocket server is running on port 3001
- Check browser console for connection errors

**Orders not appearing in KDS?**
- Verify both tabs are connected (check "Online" status)
- Refresh the KDS page to reconnect

**Can't switch modes?**
- Click the Home icon in the top-right corner to return to mode selector
