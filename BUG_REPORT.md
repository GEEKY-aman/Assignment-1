# Bug Report — Order Management System

## Issue 1: SQL Injection in Customer Search

- **What**: The customer search endpoint builds SQL queries using string concatenation with unsanitized user input.
- **Where**: `backend/src/routes/customers.js`, line 19
  ```js
  const query = "SELECT * FROM customers WHERE name ILIKE '%" + name + "%'";
  ```
- **Why**: This is a **critical security vulnerability**. An attacker can inject arbitrary SQL via the `name` query parameter (e.g., `'; DROP TABLE customers; --`), leading to data theft, data deletion, or full database compromise.
- **How to fix**: Use parameterized queries:
  ```js
  const result = await pool.query(
    "SELECT * FROM customers WHERE name ILIKE $1",
    [`%${name}%`]
  );
  ```

---

## Issue 2: N+1 Query Problem in GET /api/orders

- **What**: The "get all orders" endpoint fetches all orders first, then runs **two additional queries per order** (one for customer, one for product) in a loop.
- **Where**: `backend/src/routes/orders.js`, lines 6–30 (the `GET /` handler)
- **Why**: This is a severe **performance problem**. For `N` orders, it executes `1 + 2N` database queries. With 100 orders, that's 201 queries instead of 1. This causes slow response times and unnecessary database load.
- **How to fix**: Replace the loop with a single query using `JOIN`:
  ```sql
  SELECT o.*, c.name as customer_name, c.email as customer_email,
         p.name as product_name, p.price as product_price
  FROM orders o
  LEFT JOIN customers c ON o.customer_id = c.id
  LEFT JOIN products p ON o.product_id = p.id
  ORDER BY o.created_at DESC
  ```

---

## Issue 3: Race Condition in Order Creation (No Transaction)

- **What**: The order creation endpoint performs three separate operations (check inventory → insert order → decrement inventory) without wrapping them in a database transaction.
- **Where**: `backend/src/routes/orders.js`, lines 54–89 (the `POST /` handler)
- **Why**: This is a **data integrity bug**. Two concurrent requests for the same product could both pass the inventory check, both create orders, and decrement inventory twice — resulting in **negative inventory**. If the insert succeeds but the inventory update fails, the order exists but inventory isn't decremented.
- **How to fix**: Use a database transaction with `BEGIN`/`COMMIT`/`ROLLBACK` and `SELECT ... FOR UPDATE` to lock the product row during the operation.

---

## Issue 4: Global Error Handler Returns 200 on Errors

- **What**: The Express error-handling middleware returns HTTP `200 OK` with `{ success: true }` when an unhandled error occurs.
- **Where**: `backend/src/index.js`, lines 23–26
  ```js
  app.use((err, req, res, next) => {
    console.log('Something happened');
    res.status(200).json({ success: true });
  });
  ```
- **Why**: This is a **correctness and reliability problem**. Clients receive a success response even when the server encounters an error, making it impossible to detect and handle failures. It also silently swallows error details, making debugging extremely difficult.
- **How to fix**: Return a proper 500 status and log the actual error:
  ```js
  app.use((err, req, res, next) => {
    console.error('Unhandled error:', err.message);
    res.status(500).json({ error: 'Internal server error' });
  });
  ```

---

## Issue 5: Hardcoded Database Credentials

- **What**: Database connection credentials (username, password, host, database name) are hardcoded directly in the source code.
- **Where**: `backend/src/config/db.js`, lines 4–10
- **Why**: This is a **security and operational issue**. Credentials in source code end up in version control, making them visible to anyone with repo access. It also makes it impossible to use different credentials per environment (dev/staging/production) without changing code.
- **How to fix**: Read credentials from environment variables:
  ```js
  const pool = new Pool({
    connectionString: process.env.DATABASE_URL,
  });
  ```
  Or use individual env vars (`PGUSER`, `PGPASSWORD`, `PGHOST`, `PGDATABASE`, `PGPORT`).

---

## Issue 6: Missing Dependency in useEffect (Frontend)

- **What**: The `useEffect` that updates `selectedProductData` when the selected product changes is missing `selectedProduct` in its dependency array.
- **Where**: `frontend/src/components/CreateOrder.js`, line 25
  ```js
  }, [products]); // Missing: selectedProduct
  ```
- **Why**: This is a **UI correctness bug**. When the user selects a different product, the product summary panel does not update because the effect only re-runs when the `products` array changes, not when `selectedProduct` changes. The user sees stale product info.
- **How to fix**: Add `selectedProduct` to the dependency array:
  ```js
  }, [products, selectedProduct]);
  ```

---

## Issue 7: No Status Transition Validation

- **What**: The "update order status" endpoint accepts any status value without validating that the transition is valid (e.g., allows changing a `delivered` order back to `pending`).
- **Where**: `backend/src/routes/orders.js`, lines 92–106 (the `PATCH /:id/status` handler)
- **Why**: This is a **data integrity issue**. Orders can be moved to illogical states (delivered → pending, shipped → confirmed), breaking business logic and audit trails. It also accepts completely invalid status values (e.g., `"foo"`).
- **How to fix**: Define allowed status transitions and validate before updating:
  ```js
  const validTransitions = {
    pending: ['confirmed', 'cancelled'],
    confirmed: ['shipped', 'cancelled'],
    shipped: ['delivered'],
    delivered: [],
  };
  ```

---

## Issue 8: Frontend API Never Checks Response Status

- **What**: All API functions in the frontend call `res.json()` without first checking if the HTTP response was successful (`res.ok`).
- **Where**: `frontend/src/api/index.js`, all functions (e.g., lines 4–6, 9–11, etc.)
- **Why**: This is a **reliability issue**. If the server returns a 500 error or network error, the frontend silently accepts whatever response body it gets (or crashes on malformed JSON). Errors are never surfaced to the user properly.
- **How to fix**: Check `res.ok` before parsing:
  ```js
  if (!res.ok) {
    const error = await res.json();
    throw new Error(error.error || 'Request failed');
  }
  return res.json();
  ```

---

## Issue 9: Insecure & Inefficient Dockerfiles

- **What**: Both Dockerfiles run the app as root, use `COPY . .` before `npm install` (breaking layer caching), use the full `node:18` image (900MB+), and have no `.dockerignore` files.
- **Where**: `backend/Dockerfile` and `frontend/Dockerfile`
- **Why**: Running as root is a **security risk** — if the app is compromised, the attacker has root access in the container. Copying everything before `npm install` means every source code change re-runs the full install. No `.dockerignore` means `node_modules` and other unnecessary files are sent to the Docker build context.
- **How to fix**: Use `node:18-alpine`, copy `package*.json` first, run `npm ci`, then copy source. Run as a non-root user with `USER node`. Add `.dockerignore` files.

---

## Issue 10: CORS Wildcard — Open to All Origins

- **What**: CORS is configured with `app.use(cors())` which uses default settings, allowing requests from **any origin**.
- **Where**: `backend/src/index.js`, line 10
- **Why**: This is a **security concern** for production. Any website can make API requests to this backend on behalf of logged-in users, enabling CSRF-like attacks if authentication is added later.
- **How to fix**: Restrict CORS to known frontend origins:
  ```js
  app.use(cors({ origin: process.env.CORS_ORIGIN || 'http://localhost:3000' }));
  ```
