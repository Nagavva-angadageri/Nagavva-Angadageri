# Clothing Listing Microproject

A lightweight REST API built with **Node.js**, **Express**, and **TypeScript** for adding and viewing clothing listing records using typed Promises and asynchronous (`async`/`await`) handlers.

---

## Features
- **Typed Data Model:** `Clothing` TypeScript interface (`id`, `name`, `category`, `size`, `condition`).
- **Typed Promises & Async/Await:** Service functions (`addClothing` and `getAllClothing`) return strongly typed `Promise<Clothing>` and `Promise<Clothing[]>` objects.
- **Input Validation:** Rejects requests missing any required clothing detail (`name`, `category`, `size`, `condition`) with a clear `400 Bad Request` JSON response.
- **REST API Endpoints:** Create and retrieve clothing listings over JSON.
- **Auto-incremented IDs:** Each added clothing item receives a sequential numeric `id` starting at `1`.
- **Direct TypeScript Execution:** Runs directly via `tsx` without a separate manual compile step.

---

## Technologies & Dependencies

### Runtime Requirements
- **Node.js** (v18+ recommended)
- **npm** (included with Node.js)

### Dependencies (`package.json`)
| Package | Version | Type | Purpose |
|---|---|---|---|
| `express` | `^5.3.0` | Dependency | HTTP server and routing framework |
| `tsx` | `^4.23.15` | Dev Dependency | Runs TypeScript files (`src/server.ts`) directly |
| `typescript` | `^7.0.2` | Dev Dependency | TypeScript compiler & type checking |
| `@types/express` | `^5.0.6` | Dev Dependency | Type definitions for Express |
| `@types/node` | `^26.6.12` | Dev Dependency | Type definitions for Node.js |

---

## Folder Structure

```text
ClothingListingMicroproject/
├── package.json            # Project metadata, scripts, and dependencies
├── package-lock.json       # Locked dependency versions
├── tsconfig.json           # TypeScript compiler configuration (strict mode)
└── src/
    ├── clothing.ts         # Clothing interface definition
    ├── clothingService.ts  # In-memory store and typed Promise functions
    └── server.ts           # Express server and REST API routes
```

---

## Setup & Running Instructions

1. **Extract the project** and open the `ClothingListingMicroproject` folder in VS Code or a terminal.
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Start the server:**
   ```bash
   npm start
   ```
   *(This executes `tsx src/server.ts`.)*
4. **Access the API:**  
   Open **http://localhost:3000** in your browser or test the endpoints with Postman, Thunder Client, or `curl`.

*(Optional type check: `npx tsc` — `tsconfig.json` has `noEmit: true` and `strict: true`.)*

---

## Access Credentials
**Not applicable.** This microproject does not use authentication, login, or user accounts. All endpoints are open locally at `http://localhost:3000`.

---

## API Endpoints

### 1. Health / Welcome Route
- **Method & Path:** `GET /`
- **Response (`200 OK`):**
  ```text
  Clothing Listing Management API is running!
  ```

### 2. Add a Clothing Listing
- **Method & Path:** `POST /api/clothes`
- **Headers:** `Content-Type: application/json`
- **Request Body:**
  ```json
  {
    "name": "Cotton Formal Shirt",
    "category": "Men",
    "size": "L",
    "condition": "Good"
  }
  ```
- **Success Response (`201 Created`):**
  ```json
  {
    "message": "Clothing added successfully",
    "clothing": {
      "id": 1,
      "name": "Cotton Formal Shirt",
      "category": "Men",
      "size": "L",
      "condition": "Good"
    }
  }
  ```
- **Error Response (`400 Bad Request` — missing field):**
  ```json
  {
    "message": "All clothing details are required"
  }
  ```

### 3. View All Clothing Listings
- **Method & Path:** `GET /api/clothes`
- **Success Response (`200 OK`):**
  ```json
  {
    "message": "Clothing details retrieved successfully",
    "clothes": [
      {
        "id": 1,
        "name": "Cotton Formal Shirt",
        "category": "Men",
        "size": "L",
        "condition": "Good"
      }
    ]
  }
  ```

### Quick `curl` Test Commands
```bash
# Check server status
curl http://localhost:3000/

# Add a clothing item
curl -X POST http://localhost:3000/api/clothes \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Cotton Formal Shirt\",\"category\":\"Men\",\"size\":\"L\",\"condition\":\"Good\"}"

# Get all clothing items
curl http://localhost:3000/api/clothes
```

---

## Notes & Limitations
- **In-memory storage:** Records are stored in an array (`clothes`) inside `src/clothingService.ts`, so data resets whenever the server restarts.
- **No database required:** Ready to run immediately after `npm install` and `npm start`.
- **Port:** Runs on port `3000` (defined in `src/server.ts`).
- **License:** ISC
