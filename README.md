# Airbnb Clone & Stay Concierge AI Assistant

A fully responsive, high-performance clone of the Airbnb homepage built using **React**, **Vite**, and **Tailwind CSS**. This project was created as part of the internship program.

## 🚀 Live Demo
Open the site on any laptop or mobile phone:
🔗 **[Live Deployed Site](https://charged-bolt-3k1sh6p.shipstatic.com)**

---

## 📋 Project Requirements Checklist

| Requirement | Status | Implementation Details |
| :--- | :--- | :--- |
| **Airbnb Clone UI Accuracy** | **Satisfied** | Replicated the navigation bar, categories scroll, main hero banner, interactive search card, properties grid, online experiences, client testimonials, and full footer. |
| **Responsive Design** | **Satisfied** | Fully optimized for mobile, tablet, and desktop views using Tailwind CSS's responsive utility classes (`sm`, `md`, `lg`). |
| **Component-Based Architecture** | **Satisfied** | Built using modular, highly reusable React components (Navbar, Properties, Experiences, Chatbot, etc.). |
| **Creative Enhancements** | **Satisfied** | Added a **Stay Concierge AI Chatbot** that dynamically filters properties and scrolls the page, a sliding Wishlist/Favorites drawer, dynamic booking price calculations, and a Dark Mode toggle. |
| **Indian Rupees (₹) pricing** | **Satisfied** | Converted all rates, cleaning fees, service charges, and totals to Rupees (₹) to localize the experience. |
| **Deployment** | **Satisfied** | Deployed live on a public URL via **ShipStatic** static hosting. |
| **Project Documentation** | **Satisfied** | Full architectural overview, setup guide, and presentation notes included in this file. |

---

## 🛠️ Architecture & Tech Stack
- **Core**: [React 19](https://react.dev/) (Component-based rendering & state management)
- **Tooling**: [Vite](https://vite.dev/) (Ultra-fast build tool and development server)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) (Responsive layout, custom theme configuration, transitions, dark-mode styling)
- **Icons**: [Lucide React](https://lucide.dev/) (Clean SVG modern icon kit)
- **Deployment**: [ShipStatic](https://shipstatic.com/) (Instant static site deployment)

### Folder Structure
```text
src/
├── assets/         # Static visual assets
├── components/     # Reusable UI React Components
│   ├── Chatbot.jsx       # Floating AI Concierge Widget
│   ├── Navbar.jsx        # Navigation bar & authentication modals
│   ├── Hero.jsx          # Banner section & background showcase
│   ├── SearchCard.jsx    # Sticky destination/guest query selector
│   ├── Destinations.jsx  # Scrolling city cards & categories list
│   ├── Properties.jsx    # Property grid, detail modals & booking logic
│   ├── Experiences.jsx   # Online tours & hosting classes section
│   ├── Testimonials.jsx  # Customer review sliders
│   └── Footer.jsx        # Standard structured links and copyright
├── context/        # React Context wrappers (Theme toggle & Wishlist state)
├── data/           # Mock listings data matching the reference mockup
└── App.jsx         # App shell linking main states and components
```

---

## 🌟 Creative Enhancements (Going Beyond the Mockup)

1. **Interactive AI Stay Concierge**:
   - Accessible via the floating bubble at the bottom right.
   - Built a parser that understands natural language queries (e.g., "show beachfront properties", "find cabins in Aspen").
   - Integrated with the main page state: clicking options inside the chat dynamically applies filters on the main page and scrolls the user to the matching properties section.
2. **Wishlist Favorites Drawer**:
   - Users can click the heart icon on any property card to save it.
   - Reusable context (`WishlistContext`) keeps track of selected items across renders.
   - Clicking the wishlist button opens a slide-out drawer list showing prices and custom removal buttons.
3. **Simulated Booking Engine**:
   - Clicking on any property card opens an immersive detail modal.
   - Users can increase/decrease the stay length, which dynamically updates the price calculations (room rate, cleaning fee, and service fee).
4. **Smooth Dark Mode**:
   - Fully supports a dark theme transition styled with curated zinc grays.

---

## ⚙️ Getting Started & Local Setup

To run the project locally on your machine:

1. **Clone/Download the files** to your local directory.
2. **Install Dependencies**:
   ```bash
   npm install
   ```
3. **Run in Development Mode**:
   ```bash
   npm run dev
   ```
   *(Open `http://localhost:5173` in your browser)*
4. **Compile Production Build**:
   ```bash
   npm run build
   ```

---

## 🎙️ Internship Presentation / Demo Talking Points

If you need to present this project for evaluation, here is a recommended outline for your demo:

### Slide 1: Introduction
- **What is it?**: A fully responsive Airbnb Homepage Clone built with React, Vite, and Tailwind CSS.
- **Goal**: Master modular web design, modern state contexts, and go beyond basic replication by adding complex user interactions (chatbot, theme toggling, booking updates).

### Slide 2: Tech Stack & Architecture
- **Vite & React**: Fast feedback loops with Hot Module Replacement (HMR).
- **Tailwind CSS**: Efficient, utility-first layout styling.
- **Context API**: Handles global theme toggles and wishlisting without prop-drilling.

### Slide 3: Highlight: Interactive AI Chatbot
- **The Challenge**: Standard clones feel static.
- **The Solution**: An integrated chat widget that parses user requests (such as "Show cabins" or "Search Barcelona") to dynamically adjust the listings grid state and scroll the window to the results.

### Slide 4: Responsive & Localized Design
- Demonstrate responsiveness by showing mobile screens vs. desktop.
- Explain localization: prices are formatted in Indian Rupees (₹) with mock calculations for fees.

### Slide 5: Deployment & Learnings
- **Hosting**: Deployed live on ShipStatic.
- **Key Takeaways**: Component separation, unified state flows, responsive grid systems, and custom animations.
