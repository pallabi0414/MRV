# DabbaDash: LastMile Bite Battle 🛵🍛
### Hyperlocal Delivery Management & Order Tracking Web Dashboard

DabbaDash is a high-performance, responsive frontend dashboard designed for cloud kitchens operating multiple virtual restaurant brands from single commissary facilities. It synchronizes incoming orders across brands, tracks preparation stages through a 5-step lifecycle stepper, optimizes rider dispatch using vehicle capacity and sector proximity, clusters orders within 2.5km hyperlocal radii for batch delivery, and provides customer live order tracking with animated vehicle movement.

---

## 🚀 Key Features Implemented

### 1. Core Features (Must-Have)
- **Multi-Brand Order Aggregation Feed**: Consolidates orders across 3 virtual brands (**Biryani Box**, **Burger Den**, and **Chai Point**) on a unified central board with distinct brand badges, color palettes, and quick filters.
- **5-State Order Preparation Lifecycle Stepper**:
  - `Received` ➔ `In Kitchen` (Cooking) ➔ `Packed` ➔ `Out for Delivery` (Dispatched) ➔ `Delivered`.
  - 1-click status advancement, live preparation elapsed timers, and stage rollback support.
- **Delivery Rider Dispatch Console**:
  - 6 active delivery couriers (*Ramesh, Suresh, Priya, Amit, Deepa, Vikram*).
  - Vehicle types: EV Scooter, Motorbike, and Bicycle.
  - Cargo capacity meters (e.g., 2/3 bags loaded, full capacity alerts).
  - **Smart Auto-Recommendation Heuristic**: When an order is packed, the system recommends couriers in the matching sector with available bag capacity (e.g., recommending *Ramesh* for Sector B).
- **Hyperlocal Delivery Radius Batcher**:
  - Automatically identifies eligible packed orders bound for the same neighborhood within a 2.5km cluster.
  - Generates batch dispatch runs with ~35% route transit distance savings and multi-order incentives.
- **Customer Order Tracking Mock-Up**:
  - Customer-facing live tracking screen featuring an **animated 5-step status stepper** synchronized in real time with the kitchen dispatch board.
  - **Animated Delivery Scooter**: Moves smoothly along the transit progress track towards destination as ETA decrements.
  - Live estimated delivery countdown (decreasing in real time).
- **Cloud Kitchen Performance Metrics (KPIs)**:
  - Top operational metrics: Active Orders in Kitchen, Average Kitchen Prep Time (minutes), Pending Dispatches, Active Courier fleet count, On-Time SLA rate, and Total Revenue.

### 2. Stretch Features (Good-to-Have)
- **Interactive Hyperlocal Sector Map**:
  - Embedded Leaflet map showing the central commissary hub, Sector A/B/C/D 2.5km radius boundaries, live courier telemetry pins, and customer order destinations with interactive popups.
- **Kitchen Bottleneck Alert**:
  - Automatically detects orders lingering in `In Kitchen` for > 20 minutes (like Order #103) and displays a **flashing red alert banner** with an instant "Expedite" priority action.
- **Rider Payout & Trip Calculator**:
  - Calculates transparent earnings: Base pay (₹40/drop) + Mileage (₹12/km) + Peak surge boost (25%) + Hyperlocal batch bonuses (+₹25/order) with simulated UPI settlement.
- **Customer SMS Tracking Link Simulator**:
  - Mobile phone simulator that generates instant automated SMS notifications with live order tracking web links.

---

## 🛠️ Tech Stack & Architecture
- **Framework**: React 18+ with TypeScript
- **Bundler**: Vite
- **Styling**: Tailwind CSS with custom sleek dark theme for commissary environments
- **Icons**: Lucide React
- **Mapping**: Leaflet + OpenStreetMap / CartoDB tiles
- **State Management**: Reactive custom store with `localStorage` persistence and cross-tab/cross-view event broadcast.

---

## 🏁 Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Development Server
```bash
npm run dev
```

### 3. Build for Production
```bash
npm run build
```

---

## 🎬 What a Good Demo Looks Like (Step-by-Step)
1. **View Order #104** (*'Burger Den' - 2 Burgers, Fries*) in the **In Kitchen (Cooking)** column.
2. Click **'Mark Packed'**. The ticket advances to **Packed**.
3. Notice the system automatically highlights and recommends assigning Courier **'Ramesh (Zone 2 / Sector B)'** based on proximity and capacity.
4. Click **'Auto-Assign: Ramesh'** and then **'Dispatch'**. The order moves to **Out for Delivery**.
5. Click **'Track'** or use the top helper button to open the **Customer Live Tracker**:
   - The status stepper immediately updates to **'Courier Assigned - Ramesh is picking up your food!'**.
   - Watch the animated scooter icon move smoothly towards the delivery location as the live ETA timer counts down in real time!
