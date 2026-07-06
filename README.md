# Interactive Analytical Dashboard

A fully responsive, premium, and real-time interactive analytical dashboard built using **React**, **Vite**, **Recharts**, and **Tailwind CSS**. This dashboard offers live data simulations, comprehensive transaction CRUD management, multi-dimensional filters, and a toggleable dark/light theme designed with a clean, high-performance UI.

---

## 📋 Project Features & Highlights

| Feature | Status | Implementation Details |
| :--- | :--- | :--- |
| **KPI Metric Cards** | **Live & Interactive** | Dynamically tracks and calculates overall revenue, transaction count, average order value (AOV), and conversion rate. |
| **Interactive Charting** | **Live & Interactive** | Visualizes transaction volumes, category breakdowns, and device usage trends via responsive Recharts graphs with hover interactions. |
| **Simulator Control Center** | **Live & Interactive** | Generates real-time synthetic sales at variable speeds (slow, normal, fast) with random users, products, regions, and payment states. |
| **CRUD Transaction Manager** | **Live & Interactive** | Allows full addition, editing, and deletion of transaction records, syncing directly to the browser's `localStorage` for persistence. |
| **Multi-Dimensional Filters** | **Live & Interactive** | Supports live searches and filters by Product Category, Region, Order Status, Device, and Date Ranges, instantly updates charts. |
| **Theme Customization** | **Live & Interactive** | A dark mode toggle utilizing a curated slate and zinc palette with smooth micro-animations. |
| **Responsive Layout** | **Live & Interactive** | Fully optimized for desktop, tablet, and mobile views with a slide-out navigation drawer. |

---

## 🛠️ Architecture & Tech Stack

- **Core Framework**: [React 19](https://react.dev/) (Functional components, hooks, custom context state manager)
- **Build System**: [Vite](https://vite.dev/) (Ultra-fast Hot Module Replacement)
- **Styling Engine**: [Tailwind CSS v4](https://tailwindcss.com/) (Fluid design tokens, glassmorphism, responsive utilities)
- **Data Visualization**: [Recharts](https://recharts.org/) (Interactive SVG charts)
- **Icon Assets**: [Lucide React](https://lucide.dev/) (Consistent modern clean vector icon pack)
- **Database/Storage**: [HTML5 LocalStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) (Persistent offline browser state storage)

### Project Folder Structure
```text
src/
├── assets/         # Static visual resources (icons, logos)
├── components/     # Reusable UI & Functional Components
│   ├── Sidebar.jsx          # Collapsible navigation side panel
│   ├── Header.jsx           # Main top-bar with theme toggle and user settings
│   ├── KPICards.jsx         # Statistical key metric summaries
│   ├── DashboardCharts.jsx  # Interactive data visualizations (Recharts)
│   ├── DataTable.jsx        # Data grid with filtering, sorting, and inline editing
│   ├── TransactionModal.jsx # Popup form for adding or updating transactions
│   └── SimulatorControl.jsx # Simulated data generation engine controls
├── context/        # Global State Management
│   ├── DashboardContext.jsx # Handles CRUD transactions, simulator interval, and filters
│   └── ThemeContext.jsx     # Handles light/dark interface state transitions
├── data/           # Mock transactional data structures
│   ├── dashboardMockData.js # Baseline mock entries, device lists, and products
│   └── mockData.js          # Generic seed data fallback
├── App.jsx         # Core app layout rendering and state wiring
├── index.css       # Tailwind stylesheet, custom variables, and root configurations
└── main.jsx        # App entrypoint and renderer mounting
```

---

## ⚙️ Getting Started & Local Setup

To run this dashboard locally on your machine:

1. **Clone or Download the Repository**:
   Extract all contents into your workspace directory.
   
2. **Install Required Packages**:
   Ensure you have [Node.js](https://nodejs.org/) installed. Run the following command in your terminal:
   ```bash
   npm install
   ```

3. **Launch the Development Server**:
   Start Vite's live dev server:
   ```bash
   npm run dev
   ```
   *(Open `http://localhost:5173` in your browser)*

4. **Compile Production Build**:
   Generate clean static assets ready for deployment:
   ```bash
   npm run build
   ```

---

## 🎙️ Presentation / Evaluation Talking Points

If presenting this project for evaluation, highlight the following:

### 1. Unified State Flow & React Context
Explain how `DashboardContext` serves as the central hub of state. It handles:
* The simulation loop (re-triggering clean React updates).
* Filtering logic that acts as a client-side database querying layer.
* Synchronous updates between the transaction table, metrics cards, charts, and local storage.

### 2. Live Simulator Engine
Demonstrate the live transaction generator:
* It simulates background user purchases under a customizable interval.
* Users can witness real-time metric spikes and chart updates instantly.

### 3. Client-Side CRUD & Persistence
Demonstrate full CRUD flow by adding a custom transaction, editing its payment state, and deleting a record. Reload the browser page to show that the state persists via `localStorage`.

### 4. Interactive Cross-Filtering
Explain that clicking on data filters or searching immediately updates the key analytics, demonstrating interactive and dynamic visualization principles.

