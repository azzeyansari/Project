# Self-Managed Logging Aggregator - UI Demo

A production-ready, static UI demonstration for a logging aggregator system with hardcoded sample data. Built with React, TypeScript, Tailwind CSS, and Recharts.

## Features

- **Dashboard**: Summary metrics, real-time charts, and anomaly detection
- **Logs Explorer**: Filterable, sortable log table with detailed view
- **Metrics**: Latency percentiles (P50/P95/P99), completeness tracking, and alert rules
- **Settings**: Configuration options and data export

## Prerequisites

- Node.js (v18 or higher)
- npm or yarn

## Installation & Running

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

The application will be available at `http://localhost:8080`

## Demo Steps - Evaluation Checklist

Follow these steps to demonstrate each evaluation criterion:

### 1. Log Collection & Completeness

**Where**: Dashboard page (default view)
- View the **"Completeness"** card showing 99.78% (calculated as Received / Expected × 100)
- See the **"Ingestion Completeness"** chart showing 5-minute windows
- Formula is displayed: `(Received / Expected) × 100`

**To reproduce**:
1. Open the application
2. Look at the second card from the left
3. Hover over the completeness chart to see exact values per window

### 2. Real-Time Handling & Latency

**Where**: Dashboard and Metrics pages
- Dashboard shows **"Avg Latency (P95)"** card with current value (183ms)
- Metrics page shows detailed latency breakdown:
  - P50 (median): 44ms
  - P95 (95th percentile): 183ms
  - P99 (99th percentile): 310ms
- Time-series chart shows latency trends over last 2 hours

**To reproduce**:
1. Click "Metrics" in navigation
2. View the latency percentile cards at the top
3. Examine the "Latency Percentiles" chart
4. Hover over chart lines to see exact values

### 3. Cloud Stability

**Where**: Top navigation bar (all pages)
- Status pills show **"AWS: OK"** and **"K8s: OK"** with green indicators
- Animated pulse effect shows live status
- Environment selector (Local/Staging/Production)

**To reproduce**:
1. Look at the top-right corner of any page
2. See the green status badges with pulsing indicators

### 4. Data Accuracy & SQL Behavior

**Where**: Logs Explorer page
- Demonstrates "join" behavior between logs and analysis tables
- Logs table shows 55 entries with filterable/sortable columns
- Click any row to see joined data:
  - Base log information (timestamp, source, level, message)
  - Associated analysis (pattern, anomaly score, tags)
  - Raw JSON data
  - Similar events timeline

**To reproduce**:
1. Click "Logs Explorer" in navigation
2. Filter to "ERROR" level logs
3. Click on any log row to open detail modal
4. Observe how log data is joined with analysis data
5. View the "Analysis" section showing pattern extraction and anomaly scoring

### 5. Metrics Assessment & Anomaly Detection

**Where**: Dashboard and Metrics pages
- Dashboard shows **"Anomalies Detected"** card (10 high-score anomalies)
- Recent Anomalies table shows:
  - Anomaly score (0.0-1.0 range)
  - Extracted pattern
  - Tags (classification)
  - Source and timestamp
- Click any anomaly to view full analysis

**To reproduce**:
1. View Dashboard page
2. Look at "Anomalies Detected" card (top-right)
3. Scroll to "Recent Anomalies" table
4. Click any anomaly to see detailed analysis
5. Visit Metrics page to see alert rules and their statuses

## Additional Features

### Filtering & Sorting
- **Logs Explorer**: Filter by time range, level (INFO/WARN/ERROR), source, and text search
- **Sorting**: Click column headers to sort by timestamp, source, or level
- **Pagination**: Adjust page size (25/50/100 items per page)

### Data Export
- **Settings page**: Click "Export Current View as JSON" to download data
- Simulates exporting logs, metrics, and analysis data

### Alert Rules
- **Metrics page**: View 5 configured alert rules with:
  - Current status (OK/WARNING/ALERT)
  - Threshold values
  - Last triggered timestamp

## Architecture

### Data Structure (see `src/data/mockData.ts`)

```typescript
// Logs: 55 entries with ERROR, WARN, and INFO levels
interface Log {
  id: string;
  timestamp: string;
  source: string; // e.g., "payment-service", "auth-service"
  level: 'INFO' | 'WARN' | 'ERROR';
  message: string;
  raw_json: any;
}

// Analysis: 10 entries with anomaly detection results
interface Analysis {
  id: string;
  log_id: string; // Foreign key to Log
  pattern: string; // Extracted template
  anomaly_score: number; // 0.0-1.0
  tags: string[]; // Classifications
  model_version: string;
  analyzed_at: string;
}

// Metrics: Completeness windows (5-minute intervals)
interface MetricWindow {
  start: string;
  end: string;
  expected: number;
  received: number;
  completeness: number; // Percentage
}

// Latency: Performance windows
interface LatencyWindow {
  timestamp: string;
  p50: number; // milliseconds
  p95: number;
  p99: number;
}
```

### Component Structure

```
src/
├── components/
│   ├── Navigation.tsx          # Top navigation bar
│   ├── Dashboard.tsx           # Main dashboard with metrics
│   ├── LogsExplorer.tsx        # Filterable log table
│   ├── LogDetailModal.tsx      # Detailed log view
│   ├── Metrics.tsx             # Charts and alert rules
│   └── Settings.tsx            # Configuration options
├── data/
│   └── mockData.ts             # All hardcoded sample data
└── App.tsx                     # Main app with routing
```

## Technology Stack

- **React 18**: Component framework
- **TypeScript**: Type safety
- **Tailwind CSS**: Styling and design system
- **Recharts**: Charts and data visualization
- **React Router**: Client-side routing
- **shadcn/ui**: UI component library
- **Vite**: Build tool and dev server

## Design System

The application uses a semantic color system defined in `src/index.css`:

- **Primary (Blue)**: Main actions, navigation highlights
- **Success (Green)**: OK status, completeness indicators
- **Warning (Amber)**: Warnings, P95 latency
- **Destructive (Red)**: Errors, critical alerts
- **Info (Cyan)**: Informational elements

All colors are HSL-based for consistent theming.

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

## Accessibility

- Keyboard navigation supported
- ARIA labels on interactive elements
- Semantic HTML structure
- Focus indicators on all interactive elements

## Performance

- All data is in-memory (no API calls)
- Virtualized rendering for large log tables
- Optimized chart rendering with Recharts
- Responsive design for desktop and tablet

## Future Enhancements

This static demo could be extended with:
- WebSocket connection for real-time updates
- Backend API integration
- Advanced filtering with query language
- Log aggregation and grouping
- Custom dashboards and saved views
- User authentication and multi-tenancy

## License

MIT

## Support

For issues or questions, please refer to the project documentation or contact the development team.
