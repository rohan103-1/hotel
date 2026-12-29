# Hotel Rate Comparator

A full-stack hotel rate comparator powered by **Temporal.io**, **Node.js**, and **React**. Users search by city and stay dates in the frontend, and the Express backend triggers a Temporal Workflow that queries two mock supplier APIs in parallel, handles retries, timeouts, and cancellations, and returns the cheapest available rate.

## Tech Stack

- **Frontend:** React 18, TypeScript, Vite
- **Backend API:** Node.js, Express, TypeScript
- **Orchestration:** Temporal SDK (`@temporalio/client`, `@temporalio/worker`, `@temporalio/workflow`, `@temporalio/activity`)
- **Testing:** Jest, `ts-jest`, `@temporalio/testing`

## Project Structure

```text
hotel-rate-comparator/
├── backend/
│   ├── src/
│   │   ├── activities/
│   │   │   └── suppliers.activity.ts      # Axios calls to Supplier A & B with cancellation signals
│   │   ├── mock-suppliers/
│   │   │   └── supplier.routes.ts         # /supplierA/hotels & /supplierB/hotels with failure modes
│   │   ├── workflows/
│   │   │   └── hotelSearch.workflow.ts    # Parallel fan-out, retry policy, timeout, rate selection
│   │   ├── server.ts                      # Express API (/api/search-hotels) + cancellation bridge
│   │   ├── types.ts                       # Shared TypeScript interfaces
│   │   └── worker.ts                      # Temporal Worker on task queue "hotel-search-queue"
│   ├── tests/
│   │   └── hotelSearch.workflow.test.ts   # 10 unit & workflow scenario tests
│   ├── jest.config.js
│   ├── package.json
│   └── tsconfig.json
├── frontend/
│   ├── src/
│   │   ├── App.tsx                        # Search form, loading state, result & error display
│   │   └── main.tsx
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   └── vite.config.ts
├── .gitignore
└── README.md
```

## 1. Prerequisites

Make sure you have the following installed:

- **Node.js (v18+):** Check with `node -v` and `npm -v` ([nodejs.org](https://nodejs.org/))
- **Git:** Check with `git --version` ([git-scm.com](https://git-scm.com/downloads))
- **Temporal CLI:** Check with `temporal --version`

### Installing Temporal CLI

**Windows:**
1. Download the **Windows AMD64 / x64** `.zip` (or **ARM64** for Snapdragon PCs) from the [Temporal CLI installation guide](https://docs.temporal.io/cli).
2. Create `C:\temporal` and extract `temporal.exe` directly into `C:\temporal\temporal.exe`.
3. Add `C:\temporal` to your **User `Path`** environment variable in PowerShell:
   ```powershell
   [Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";C:\temporal", "User")
   ```
4. Close and reopen PowerShell / VS Code, then verify with `temporal --version`.

**macOS:**
```bash
brew install temporal
```

**Linux:**
Follow the [Temporal CLI installation guide](https://docs.temporal.io/cli).

## 2. Clone & Install Dependencies

```bash
git clone [https://github.com/sumit1234455/hotel-rate-comparator.git](https://github.com/sumit1234455/hotel-rate-comparator.git)
cd hotel-rate-comparator
```

Install dependencies for both `backend` and `frontend`:

**Windows (PowerShell):**
```powershell
cd backend; npm install
cd ..\frontend; npm install
cd ..
```

**macOS / Linux:**
```bash
cd backend && npm install
cd ../frontend && npm install
cd ..
```

## 3. Run the Project (4 Separate Terminal Tabs)

Open the project folder in VS Code, open **4 separate terminal tabs** (`Ctrl + ~` on Windows or `` Cmd + ` `` on macOS, then click `+`), and run one service per tab.

| Tab | Service | Windows (PowerShell) | macOS / Linux | URL / Queue |
| --- | --- | --- | --- | --- |
| 1 | Temporal Server | `temporal server start-dev` | `temporal server start-dev` | Web UI: `http://localhost:8233` \| gRPC: `localhost:7233` |
| 2 | Backend API & Mock Suppliers | `cd backend; npm run dev:server` | `cd backend && npm run dev:server` | `http://localhost:4000` |
| 3 | Temporal Worker | `cd backend; npm run dev:worker` | `cd backend && npm run dev:worker` | Task Queue: `hotel-search-queue` |
| 4 | React Frontend | `cd frontend; npm run dev` | `cd frontend && npm run dev` | `http://localhost:5173` |

*(Note: Windows PowerShell 5.1 uses `;` instead of `&&` to chain commands on one line.)*

## 4. Verify & Test the App

### Frontend Check

1. Open `http://localhost:5173` in your browser.
2. Click **Search Hotels** (defaults: `Mumbai`, `2026-05-10`, `2026-05-12`).
3. Expected output: **Budget Stay Mumbai — $130 — Supplier B**.

### Temporal Web UI Check

1. Open `http://localhost:8233`.
2. Select the completed workflow (`hotel-search-...`) to inspect the parallel `fetchSupplierA` and `fetchSupplierB` activity executions.

### Edge-Case API Tests

<details>
<summary><strong>Windows (PowerShell — uses <code>curl.exe</code>)</strong></summary>

```powershell
# Normal search
curl.exe -X POST http://localhost:4000/api/search-hotels -H "Content-Type: application/json" -d '{\"city\":\"Delhi\",\"checkIn\":\"2026-06-01\",\"checkOut\":\"2026-06-03\"}'

# Supplier A fails (falls back to Supplier B)
curl.exe -X POST http://localhost:4000/api/search-hotels -H "Content-Type: application/json" -d '{\"city\":\"Delhi\",\"checkIn\":\"2026-06-01\",\"checkOut\":\"2026-06-03\",\"simulationMode\":\"failA\"}'

# Supplier A takes >5s (times out and returns Supplier B)
curl.exe -X POST http://localhost:4000/api/search-hotels -H "Content-Type: application/json" -d '{\"city\":\"Delhi\",\"checkIn\":\"2026-06-01\",\"checkOut\":\"2026-06-03\",\"simulationMode\":\"delayA\"}'

# Supplier A fails twice, succeeds on attempt 3 (retry policy)
curl.exe -X POST http://localhost:4000/api/search-hotels -H "Content-Type: application/json" -d '{\"city\":\"Delhi\",\"checkIn\":\"2026-06-01\",\"checkOut\":\"2026-06-03\",\"simulationMode\":\"flakyA\"}'

# Both return empty (No hotels found)
curl.exe -X POST http://localhost:4000/api/search-hotels -H "Content-Type: application/json" -d '{\"city\":\"Delhi\",\"checkIn\":\"2026-06-01\",\"checkOut\":\"2026-06-03\",\"simulationMode\":\"emptyBoth\"}'

# Both fail (HTTP 502 error)
curl.exe -X POST http://localhost:4000/api/search-hotels -H "Content-Type: application/json" -d '{\"city\":\"Delhi\",\"checkIn\":\"2026-06-01\",\"checkOut\":\"2026-06-03\",\"simulationMode\":\"failBoth\"}'
```

</details>

<details>
<summary><strong>macOS / Linux (Bash / Zsh)</strong></summary>

```bash
# Normal search
curl -X POST http://localhost:4000/api/search-hotels \
  -H "Content-Type: application/json" \
  -d '{"city":"Delhi","checkIn":"2026-06-01","checkOut":"2026-06-03"}'

# Supplier A fails (falls back to Supplier B)
curl -X POST http://localhost:4000/api/search-hotels \
  -H "Content-Type: application/json" \
  -d '{"city":"Delhi","checkIn":"2026-06-01","checkOut":"2026-06-03","simulationMode":"failA"}'

# Supplier A takes >5s (times out and returns Supplier B)
curl -X POST http://localhost:4000/api/search-hotels \
  -H "Content-Type: application/json" \
  -d '{"city":"Delhi","checkIn":"2026-06-01","checkOut":"2026-06-03","simulationMode":"delayA"}'

# Supplier A fails twice, succeeds on attempt 3 (retry policy)
curl -X POST http://localhost:4000/api/search-hotels \
  -H "Content-Type: application/json" \
  -d '{"city":"Delhi","checkIn":"2026-06-01","checkOut":"2026-06-03","simulationMode":"flakyA"}'

# Both return empty (No hotels found)
curl -X POST http://localhost:4000/api/search-hotels \
  -H "Content-Type: application/json" \
  -d '{"city":"Delhi","checkIn":"2026-06-01","checkOut":"2026-06-03","simulationMode":"emptyBoth"}'

# Both fail (HTTP 502 error)
curl -X POST http://localhost:4000/api/search-hotels \
  -H "Content-Type: application/json" \
  -d '{"city":"Delhi","checkIn":"2026-06-01","checkOut":"2026-06-03","simulationMode":"failBoth"}'
```

</details>

## 5. Run Automated Scenario Tests

**Windows (PowerShell):**
```powershell
cd backend
$env:NODE_OPTIONS="--experimental-vm-modules"; npm test
```

**Windows (Command Prompt):**
```cmd
cd backend
set NODE_OPTIONS=--experimental-vm-modules && npm test
```

**macOS / Linux:**
```bash
cd backend && NODE_OPTIONS=--experimental-vm-modules npm test
```

### Covered Scenarios (10 Tests)

- Supplier A cheaper → returns Supplier A
- Supplier B cheaper → returns Supplier B
- Both return the same rate → deterministically picks Supplier A
- Supplier A fails, B succeeds → returns Supplier B
- Both fail → returns error (`"Both hotel suppliers failed to respond."`)
- One returns empty → uses available result
- Both return empty → returns `null` (`"No hotels found"`)
- Supplier A fails twice before success → succeeds via retry policy
- One supplier takes more than 5 seconds → times out/cancels slow activity, returns the other
- User cancels request mid-way → stops workflow gracefully

## Troubleshooting

- **`temporal` is not recognized after updating `PATH`:** Completely close and reopen all VS Code and terminal windows so the updated environment variables are loaded.
- **`ts-node` is not recognized:** Make sure you ran `npm install` inside the `backend` folder before running `npm run dev:server`.
- **Jest `beforeAll` 30-second timeout on first run:** Temporal downloads a local test server binary the first time tests run. If your network is slow or resets the download, increase the `beforeAll` hook timeout in `backend/tests/hotelSearch.workflow.test.ts` to `120000` (2 minutes):
  ```typescript
  beforeAll(async () => {
    testEnv = await TestWorkflowEnvironment.createTimeSkipping();
  }, 120000);
  ```

## Known Limitations & Assumptions

- Mock supplier endpoints (`/supplierA/hotels`, `/supplierB/hotels`) run inside the same Express server (`localhost:4000`) for easy local evaluation.
- Ties in hotel prices deterministically select **Supplier A**.
- Each supplier activity has a `5 second` `startToCloseTimeout` and up to `3` retry attempts (`500ms` initial interval, `2x` backoff).
- Disconnecting the HTTP request triggers `handle.cancel()` on the Temporal workflow and forwards the `cancellationSignal` to Axios.
- Jest requires `NODE_OPTIONS=--experimental-vm-modules` because Temporal's workflow bundler uses dynamic imports internally.