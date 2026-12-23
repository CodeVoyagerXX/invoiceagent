# InvoiceAgent

A Next.js front-end prototype for an AI-powered accounts payable assistant. It includes a marketing landing page and a dashboard that shows how an invoice agent could present extracted line items, tax and vendor details, confidence scores and review flags.

**Status:** UI prototype. There is no AI or invoice-processing backend in this repo yet, and the dashboard shows sample data.

## Features

- **Landing page** (`/`): product pitch, feature highlights and call to action
- **Dashboard** (`/dashboard`): invoice review view with extracted fields, confidence scores and manual-review flags
- **Light and dark themes** with a theme toggle
- **Responsive layout** built with Tailwind CSS and shadcn/ui components

## Tech stack

- Next.js, React and TypeScript
- Tailwind CSS with shadcn/ui (Radix UI) components
- Zod and React Hook Form for form validation
- next-themes for dark mode
- Netlify deployment config (`netlify.toml`)

## Run locally

The app lives in `project-bolt-sb1-1ksq9rcq/project`.

```bash
cd project-bolt-sb1-1ksq9rcq/project
npm install
npm run dev
```

Then open http://localhost:3000. Other scripts: `npm run build`, `npm run start`, `npm run lint` and `npm run typecheck`.
