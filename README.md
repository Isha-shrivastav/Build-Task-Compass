# Build-Task-Compass
🧭 Task Compass

Task Routing Simulator — Simulate • Route • Optimize • Deliver

Task Compass is an interactive dashboard that visualizes how tasks are intelligently routed across a network of distributed servers in real-time, based on priority, latency, and load-balancing strategy.

Show Image


📋 Overview

Task Compass simulates a task-dispatch system where incoming tasks are routed from a central Dispatch Center to one of four regional servers — Server A (North), Server B (West), Server C (East), and Server D (South) — based on configurable routing strategies and live performance conditions.

✨ Features


🎛️ Simulation Controls

Configurable routing strategy (e.g. Optimized / Latency-Aware)
Adjustable task volume slider
Priority mode selector (Low / Medium / High)
Live re-routing toggle



🗺️ Interactive Routing Map

Visual connections between Dispatch Center and regional servers
Color-coded routes per server destination
Real-time task markers moving along active routes



📥 Task Queue

Live feed of tasks with priority level and routing status
Quick view of routed vs. pending tasks



📊 Performance Metrics

Average latency
Throughput (tasks/min)
Success rate
Re-route count



🔍 Filters

Filter by task type and region





🖥️ Dashboard Summary

MetricValueTotal Tasks120Routed108Avg. Latency84 msSuccess Rate98.6%

🛠️ Tech Stack


Update this section with the actual stack used (e.g. React, Tailwind CSS, D3.js, etc.)




Frontend: React / HTML + CSS + JS
Visualization: SVG / Canvas for routing map
State Management: useState / Context API


🚀 Getting Started

bash# Clone the repository
git clone https://github.com/<your-username>/task-compass.git

# Navigate into the project
cd task-compass

# Install dependencies
npm install

# Run the development server
npm run dev

📁 Project Structure

task-compass/
├── src/
│   ├── components/
│   │   ├── SimulationControls.jsx
│   │   ├── RoutingMap.jsx
│   │   ├── TaskQueue.jsx
│   │   └── PerformanceMetrics.jsx
│   ├── App.jsx
│   └── index.js
├── public/
├── package.json
└── README.md

🗺️ Roadmap


 
