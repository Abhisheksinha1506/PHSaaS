# Product Hunt SaaS Dashboard

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

![product-hunt-saas-dashboard Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (TypeScript/CSS)"]
        UI["package.json, dev-pulse-tab.tsx"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["DevPulseTab, TrendTrackerTab, LaunchIntelTab, AnalyticsTab"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["HTTP/Fetch, React"]
        Audit["[AUDIT] No CI/CD workflow (.github/workflows)"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>

## Getting Started

### Environment Setup

1. Create a `.env.local` file in the root directory:
```bash
# Product Hunt API Token
# Get your token from: https://api.producthunt.com/v2/oauth/applications
PRODUCT_HUNT_API_TOKEN=your_product_hunt_api_token_here
```

2. Replace `your_product_hunt_api_token_here` with your actual Product Hunt API token.

### Running the Development Server

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Next.js dev server with Turbopack (`next dev --turbopack`) |
| `npm run build` | Build production bundle (`next build --turbopack`) |
| `npm run start` | Start Next.js production server |
| `npm run lint` | Run ESLint (`eslint`) |
