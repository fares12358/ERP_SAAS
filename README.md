# ERP — multi-tenant SaaS for small and medium businesses

A multi-tenant ERP for small and medium businesses: sales invoicing, warehouse and inventory management, expense tracking, customers and suppliers, multi-branch operations, a role-based team system, and dashboard analytics.

The product ships as two applications in two repositories: a Next.js dashboard and an Express/MongoDB API.

- **Front end** — `erb-system` (private repository)
- **Back end** — `erb-system-backend` (private repository)

This repository holds this overview only. Both source repositories are private; there is nothing to clone from here.

## Who it is for

An owner or accountant running a small trading or distribution business with one or more branches, plus the staff they give access to: a warehouse keeper, a cashier, a branch manager. The admin never shares a login; each staff member gets their own account, a set of permissions and, if they work in one branch, only that branch's data.

## What it does

**Authentication.** Email and OTP registration, a JWT session in an HttpOnly cookie with a seven-day expiry, forgot-password and reset by emailed link, and an auto-login check on every page load. Staff accounts are created by an admin rather than self-registered, and can be deactivated, which blocks both login and every later API call.

**Dashboard (admin only).** KPI cards for revenue, expenses, net profit and invoice counts, with P&L, cash-flow and analytics tabs: revenue over time, expense breakdown, payment-method split, top products and low-stock alerts. Every figure respects the active branch filter.

**Branches (admin only).** Branches with their own name, unique code, address and phone, three independent atomic invoice counters, and an optional VAT override of the workspace settings. A sidebar switcher scopes the whole UI to one branch or shows all of them.

**Team and roles.** Named permission templates that cascade to every staff member assigned to them, and staff accounts with a role or hand-picked permissions plus a branch list that decides whether they see everything, one branch, or several.

**Sales invoices.** Dynamic line items with automatic totals, partial payments, status detection (paid, partial, unpaid), branch-coded sequential numbers, stock decrement on creation, customer auto-linking, filters and PDF or Excel export.

**Products and warehouse.** A product catalog with SKU generation, cost and selling price, stock and low-stock threshold, plus a movement history with reasons and a stock-value summary. Every manual stock change writes a movement record and an auto-generated warehouse invoice.

**Warehouse invoices (read-only).** The documents produced by stock movements, never created directly from the UI, with payment recording and PDF export.

**Suppliers and customers.** Directories with per-supplier financial summaries and full purchase history, and per-customer lifetime figures with invoice history. Deleting either unlinks rather than blocks.

**Expenses and expense invoices.** A create-only expense form that always produces a linked expense invoice, and a read-only list for those documents with filters, KPIs and PDF export.

**Settings.** Profile editing for every user, plus workspace-level VAT configuration with an optional per-branch override.

## How it is built

| Layer | What it is |
| --- | --- |
| Front end | Next.js 16 (App Router), React 19, Tailwind CSS 4, Axios with credentials |
| API | Node.js with Express 5, ES modules |
| Database | MongoDB Atlas through Mongoose 9 |
| Auth | JWT in an HttpOnly cookie, bcrypt password hashing |
| Email | Nodemailer over Gmail for OTP and password reset |
| PDFs and spreadsheets | jsPDF with jspdf-autotable, SheetJS for Excel |
| Motion | Framer Motion |
| Deployment | Vercel, front end and API as separate projects |

## Architecture

**Workspaces.** Every admin owns a workspace and their own id is the workspace key; staff carry a `workspaceId`. Every document is tagged with its workspace, and the API resolves the workspace on every query rather than trusting the id on the request, so one code path is correct for admins and staff alike.

**Branches.** Most documents carry an optional branch id. A small set of helpers decides, per request, whether a read sees everything or one branch, and which branch a write lands in, so reads and writes stay scoped the same way.

**Permissions.** Twenty-four permission keys in eight groups (reports, invoices, customers, products, warehouse, expenses, suppliers, team). Admins bypass the checks; staff need the exact key. Each API route enforces its own key, and a role edit cascades to every staff member holding it.

**Data model.** Twelve models: user, branch, role, customer, supplier, product, invoice, stock movement, warehouse invoice, expense, expense invoice, and the registration OTP.

## Running it locally

Both applications run independently and talk over HTTP, so run them in two terminals.

```
# API — http://localhost:5000
cd erb-system-backend
npm install
cp .env.example .env     # Mongo connection string, JWT secret, mail credentials
npm run dev

# dashboard — http://localhost:3000
cd erb-system
npm install
cp .env.local.example .env.local   # NEXT_PUBLIC_API_URL=http://localhost:5000/api
npm run dev
```

The API seeds a demo workspace on demand: an admin login, branches, roles, staff, suppliers, products, invoices and expenses.

## Deployment

The two projects deploy separately to Vercel. The API's routing configuration sends all traffic to its server entry point, and the dashboard's API URL points at the deployed API's base path.
