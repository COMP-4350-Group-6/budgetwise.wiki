# The Manual of Style


# Next.js front-end


##  How to Create a New Page

Pages in the front-end live under:  
`budgetwise/src/web-app-react/src/app/`

Next.js uses a **file-based routing system** — each folder in `/app/` that contains a `page.tsx` file automatically becomes a route.

---

##  TL;DR

1. Create a new folder under `src/app/`, for example:  
   `src/app/dashboard/reports/`
2. Inside that folder, create a file named `page.tsx`.
3. Export a default React component from that file.  
4. (Optional) Add a navigation link in `src/app/dashboard/layout.tsx`.

---

##  Example

### 1️Create the Page

```tsx
// src/app/dashboard/reports/page.tsx
export default function ReportsPage() {
  return (
    <section className="card">
      <h1>Reports</h1>
      <p>Placeholder for future reports dashboard.</p>
    </section>
  )
}
```

---

### 2️ Route Registration

You **do not** need to manually register routes like in Vite.  
Next.js automatically maps folders to URLs.

The above file will be available at:

```
/dashboard/reports
```

---

### 3️ Add a Nav Link (Optional)

To make the new page accessible via the sidebar or top navbar, add a link inside:  
`src/app/dashboard/layout.tsx`

```tsx
// src/app/dashboard/layout.tsx (snippet)
<Link href="/dashboard/reports">Reports</Link>
```

This ensures navigation works just like Home, Transactions, Budget, and Insights.

---

##  Conventions

- **One route folder per page** under `src/app/`
  - Example: `src/app/dashboard/budget/page.tsx`
- **Shared UI components** (buttons, cards, charts, etc.) go under `src/components/` (can be. changed)
- **Route paths** use **kebab-case**, e.g. `/recurring-expenses`
- **Component & file names** match their folder, e.g. `ReportsPage` → `reports/page.tsx`
- **Styling:**  
  - Use global styles in `globals.css` for shared colors and layout  
  - For local overrides, create component-level `.module.css` files
- **Secrets:**  
  - Never commit API keys or tokens  
  - Use `.env.local` for sensitive environment variables
- **Testing (coming soon):**  
  - Create `*.test.tsx` files beside components or pages

---

##  Running Locally

```bash
cd budgetwise/src/web-app-react
pnpm install
pnpm dev
```

Then open the app in your browser:  
👉 [http://localhost:3000/login](http://localhost:3000/login)

---

##  Example Folder Overview

```
src/app/
  (public)/
    login/
      page.tsx
  dashboard/
    home/
      page.tsx
    budget/
      page.tsx
    reports/
      page.tsx    # newly created page
  layout.tsx
  page.tsx
```

---

