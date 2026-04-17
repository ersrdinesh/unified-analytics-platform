# Unified Analytics Platform

A production-ready, dashboard-style web application that aggregates, visualizes, and queries data from multiple sources using the **Model Context Protocol (MCP)**.

![Next.js](https://img.shields.io/badge/Next.js-14-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.5-blue)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38bdf8)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-latest-000)

---

## ✨ Features

| Feature | Description |
| --- | --- |
| **Authentication** | Mock login with role-based access (admin / analyst) |
| **Dashboard** | KPI cards, line & bar charts, sortable data table |
| **Analytics** | Tabbed views with trend analysis, comparisons, breakdowns |
| **Query Interface** | Natural language input → MCP tool invocation → structured results |
| **Data Sources** | Pluggable provider interface with two mock datasets (sales, analytics) |
| **MCP Integration** | Full simulation layer with 5 tools: `runQuery`, `fetchMetrics`, `getDataSources`, `describeDataset`, `aggregateData` |
| **Theme Support** | Light / dark / system mode via `next-themes` |
| **Drag & Drop** | Widget grid layout with `react-grid-layout` |
| **Real-time Simulation** | Live KPI updates on the Analytics page |
| **Responsive** | Mobile-first layout with collapsible sidebar |

---

## 🏗️ Architecture

```
app/                        → Next.js App Router pages & layouts
├── (auth)/login/           → Login page
├── (dashboard)/            → Dashboard layout with sidebar + top nav
│   ├── dashboard/          → Main dashboard page
│   └── analytics/          → Deep-dive analytics page
├── api/auth/               → Mock auth API route
└── api/mcp/                → MCP simulation API route

components/
├── ui/                     → shadcn/ui primitives (Button, Card, Input, etc.)
├── dashboard/              → KPI cards, sidebar, top nav, data table, query interface
├── charts/                 → Recharts wrappers (line, bar)
└── theme/                  → Theme toggle

lib/
├── mcp/                    → MCP client, tool definitions
│   ├── client.ts           → API client with typed wrappers
│   └── tools.ts            → Tool registry with JSON schemas
├── data/                   → Data provider abstraction + mock datasets
│   ├── providers.ts        → Provider interface & registry
│   ├── mock-sales.ts       → 32 order records, KPIs, time-series
│   └── mock-analytics.ts   → 16 analytics records, KPIs, time-series
└── utils/                  → cn(), formatters, helpers

hooks/                      → React Query hooks (useMcp, useDataSource)
context/                    → Auth & data-source contexts
types/                      → TypeScript type definitions
```

### Key Design Decisions

1. **Data Provider Interface** — Every data source implements `DataProvider<T>`, making it trivial to swap mock data for real APIs or databases without touching UI components.

2. **MCP Simulation** — The `/api/mcp` route mirrors the real MCP protocol. Tool definitions include JSON Schema inputs. Swapping to a real MCP server only requires changing the endpoint URL.

3. **React Query** — All data fetching uses TanStack Query for caching, deduplication, and background refetching. No raw `useEffect` + `useState` for data.

4. **shadcn/ui** — All UI primitives use the shadcn/ui pattern (Radix + CVA + Tailwind) for consistency and accessibility.

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** ≥ 18
- **npm** or **pnpm**

### Installation

```bash
# Clone and enter the directory
cd unified-analytics-platform

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:3001](http://localhost:3001) in your browser.

### Default Credentials

| Email | Password | Role |
| --- | --- | --- |
| `admin@demo.com` | `password` | Admin |
| `analyst@demo.com` | `password` | Analyst |

---

## 📡 MCP API

### Discover tools

```bash
GET /api/mcp
```

### Invoke a tool

```bash
POST /api/mcp
Content-Type: application/json

{
  "id": "req-1",
  "tool": "runQuery",
  "arguments": {
    "dataSource": "sales",
    "search": "Widget"
  }
}
```

### Available Tools

| Tool | Description |
| --- | --- |
| `runQuery` | Query records with filtering, sorting, pagination |
| `fetchMetrics` | Get KPI metrics for a data source |
| `getDataSources` | List all available data sources |
| `describeDataset` | Get schema info (columns, types, row count) |
| `aggregateData` | Run aggregations (sum, avg, count, min, max) with optional groupBy |

---

## 🎨 Theming

The app uses CSS custom properties for all colors. Edit `app/globals.css` to customize:

- `:root` — light mode tokens
- `.dark` — dark mode tokens

Toggle between light/dark/system using the moon/sun icon in the top navigation.

---

## 🔌 Adding a Data Source

1. Create a new file in `lib/data/` with your dataset
2. Implement the `DataProvider<T>` interface
3. Register it with `registerProvider()` in `lib/data/providers.ts`
4. The new source will automatically appear in the data source selector

---

## 📦 Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start development server |
| `npm run build` | Production build |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm run type-check` | TypeScript type checking |

---

## 🛠️ Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript 5.5
- **UI:** React 18 + shadcn/ui
- **Styling:** Tailwind CSS 3.4
- **State:** TanStack React Query 5 + React Context
- **Charts:** Recharts 2
- **Layout:** react-grid-layout
- **Icons:** Lucide React
- **Theme:** next-themes

---

## License

MIT
