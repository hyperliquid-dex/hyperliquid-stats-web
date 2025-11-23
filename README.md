Hyperliquid Stats

<p align="center">
A highly performant data visualization and analytics dashboard for the Hyperliquid decentralized perpetuals exchange.
Track market data, volume distribution, open interest trends, and user performance in real-time.
</p>

✨ Features

Real-time Data: Integration with the Hyperliquid API and WebSocket for live data updates.

Modular Components: Built with React and designed for easy extension and component reuse.

Responsive Design: Optimized layout using Tailwind CSS for all screen sizes.

Type Safety: Developed entirely in TypeScript for robust and predictable data handling.

💻 Tech Stack

Technology

Description

Framework

Next.js (App Router)

Language

TypeScript

Styling

Tailwind CSS

Data Fetching

Custom hooks leveraging Hyperliquid's API

Deployment

Vercel (recommended)

🚀 Getting Started

This guide will walk you through setting up and running the project locally.

Prerequisites

Ensure you have the following installed:

Node.js (v18+)

pnpm (recommended) or npm/yarn

1. Installation

Clone the repository and install dependencies using pnpm:

git clone [https://github.com/your-username/hyperliquid-stats.git](https://github.com/your-username/hyperliquid-stats.git)
cd hyperliquid-stats
pnpm install


2. Environment Variables

Create a local environment file based on the example. Although Hyperliquid's public API endpoints are generally open, external services (like a specific RPC endpoint or public rate limit key) may be required.

cp .env.example .env.local


Populate .env.local (at minimum, ensure the public API URL is correct):

# Hyperliquid API Base URL (Public Endpoint)
NEXT_PUBLIC_HYPERLIQUID_API_URL="[https://api.hyperliquid.xyz/info](https://api.hyperliquid.xyz/info)"

# Optional: If you use a custom node for secondary data
# NEXT_PUBLIC_CUSTOM_RPC="[https://some-public-rpc.com](https://some-public-rpc.com)"


3. Run Development Server

Start the application in development mode:

pnpm dev


Open http://localhost:3000 with your browser to see the result. The page will auto-update as you edit files in the app/ directory.

📂 Project Structure

├── app/                  # Next.js App Router (Routing and Layouts)
│   ├── (dashboard)/      # Main application routes
│   └── layout.tsx        # Root layout (Tailwind/Font imports)
├── components/           # Reusable React components (e.g., Chart, StatsCard)
├── lib/                  # Backend logic and utilities (API clients, data transformation)
│   └── hyperliquid-client.ts # Core API/WebSocket fetching logic
├── styles/               # Global CSS styles
├── public/               # Static assets
└── types/                # TypeScript interfaces and types


🛠️ Data Handling (Key Concepts)

Data is primarily sourced via a custom client located in lib/hyperliquid-client.ts. The application fetches:

Static Data: Market configurations, asset lists.

Historical Data: Past trades, funding rates, used for trends.

Real-time Data: Uses the WebSocket connection (implemented in lib/) for live price feeds, liquidation alerts, and open interest changes.

🤝 Contributing

Contributions are highly encouraged! If you have suggestions for new stats, charts, or improvements:

Fork the Project

Create your Feature Branch (git checkout -b feature/AmazingNewStat)

Commit your Changes (git commit -m 'Feat: Add perpetuals funding rate chart')

Push to the Branch (git push origin feature/AmazingNewStat)

Open a Pull Request

🌐 Deployment

The easiest way to deploy this Next.js app is to use the Vercel Platform.

For custom deployments, use the build command:

pnpm build
pnpm start


License

Distributed under the MIT License. See LICENSE for more information.
