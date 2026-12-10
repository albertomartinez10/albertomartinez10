<img src="assets/banner.svg" alt="Alberto Martínez Berlanga. Software engineer, product and applied AI. Barcelona." width="100%">

<p>
  <a href="https://traingenio.ai"><img src="https://img.shields.io/badge/Traingenio-traingenio.ai-2E7D32?style=flat-square" alt="Traingenio"></a>
  <a href="https://www.picgenio.ai"><img src="https://img.shields.io/badge/Picgenio-picgenio.ai-F4511E?style=flat-square" alt="Picgenio"></a>
  <a href="https://www.linkedin.com/in/alberto-mart%C3%ADnez-berlanga-4526a82b0/"><img src="https://img.shields.io/badge/LinkedIn-Alberto_Mart%C3%ADnez_Berlanga-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/based_in-Barcelona-334155?style=flat-square" alt="Based in Barcelona">
</p>

I'm a software engineer at **The Etailers**, where I build AI products end to end: from the first idea and the data model to production, releases and the numbers after launch. I run product and releases for our AI SaaS platforms, and I take on complete client projects on my own, from the first meeting to production and support.

- **What I build:** catalogue data extraction, AI-generated training, AI product imagery and custom AI tools for B2B companies.
- **How I ship:** two-week sprints, a release report every week, and nothing goes to production without being tested in a real browser with real cases.
- **What I care about:** measuring before changing things, progress you can trust while you wait, and no surprises in what a feature costs.

## Featured work

### Datagenio

<img src="assets/datagenio.svg" alt="Datagenio turns PDF price lists, Excel files and supplier websites into structured product data. Results: 118,834 products from 14 suppliers extracted for one purchasing group; 2,382 of 2,384 prices matched when a full catalogue was re-extracted from scratch; 100% of the product codes of one catalogue captured on the first run." width="100%">

An AI engine that reads supplier catalogues and returns everything they contain as clean product data: references, prices, attributes and images. It runs in production for B2B clients in different industries, with an operations dashboard for status, data quality, cost and alerts. I lead its design and development.

- **118,834 products** from 14 suppliers loaded into a purchasing group's own 31-field template, **72%** of them with real product photos, refreshed every hour.
- **542 of 542 prices** read correctly on the 16 hardest pages of a supplier price list.
- It grew out of **Catalog.IA**, an earlier multi-tenant platform I built: each client uploads its catalogue PDFs and gets searchable, editable products, with every client's data isolated from the rest.

### Traingenio

<a href="https://traingenio.ai"><img src="assets/traingenio.jpg" alt="Traingenio: documents, slides, videos and audio go in; nine training formats come out. Real examples: animated clip, presentation, infographic, interactive quiz, voice role play and battlecard." width="100%"></a>

A SaaS platform that turns a company's documentation into complete training in minutes: nine formats from the same content, on brand and in several languages, plus an LMS to assign training to each team and an assistant that answers from the company's own documents.

**My role:** product and releases. Roadmap, sprints, acceptance testing and the weekly release report.

- **Measured video quality.** An automatic benchmark scores every generated scene against the real product photo. On the same 34 scenes, average product fidelity went from **3.59 to 4.56** out of 5, and scenes rated 4 or more from **56% to 85%**.
- **Learner view from 40 s to 1.5–3.3 s** after moving the server functions next to the database.
- **About 700 automated tests** run before every release.
- **In progress:** a chat-first assistant that builds a training through conversation instead of forms.

### Picgenio

<a href="https://www.picgenio.ai"><img src="assets/picgenio.jpg" alt="Picgenio: one ordinary photo of a bottle becomes professional scenes in an office, a gym, outdoors and a library, with the product unchanged." width="100%"></a>

AI generation and editing of product images and video for e-commerce. An ordinary product photo becomes professional scenes while the product stays exactly as it is, one image at a time or for a whole catalogue, with a public API.

**My role:** new AI image-editing features and the business dashboard shared by both platforms.

### Business dashboard (internal)

The cockpit we use to run Traingenio and Picgenio: revenue, churn reasons, AI cost and margin per customer, alerts for customers who get stuck, a health score for each customer and a short analysis written by AI every morning, with the day's actions in one inbox. I built it and keep extending it.

## Client projects I run end to end

Besides the products, I lead complete client projects on my own: scoping with the client, architecture, development, deployment and support.

- **AI quoting platform** for a B2B distributor: quotes dictated by voice, prices and discounts synced every day from the client's ERP, and a PDF ready to send. A real 59-line quote dictated in 24 phrases came out with the exact total and the right product first in 57 of 59 lines. Now in testing with the client's sales team.
- **Product databases** for distributors and purchasing groups, filled from their suppliers' catalogues with Datagenio.
- **After-sales support console** with an AI assistant that answers, read-only, from the client's own systems and product catalogue. In an evaluation against production data it got 45 of 46 cases right with no unsupported figures, and the customer card opens in a median of 0.9 s. Rolling out in January 2027.
- **B2B price comparison platform** for producer members, with AI-detected equivalent products and each member seeing only its own data.
- **Voice AI agent** that follows up sales proposals by phone (pilot).

## Tech stack

<img src="https://skillicons.dev/icons?i=ts,js,nodejs,react,nextjs,vite,tailwind,supabase,postgres,prisma,mongodb,express,vercel,linux,githubactions,git&perline=8" alt="TypeScript, JavaScript, Node.js, React, Next.js, Vite, Tailwind CSS, Supabase, PostgreSQL, Prisma, MongoDB, Express, Vercel, Linux, GitHub Actions, Git">

Plus LLM APIs and AI agents, with Claude Code in my daily workflow.

## Education

**Computer Engineering**, Universitat Politècnica de Catalunya (UPC)

- [E-commerce decision-making dashboard](https://github.com/albertomartinez10/TFG): my bachelor's thesis, a business-intelligence dashboard for e-commerce.
- [EcoRoads](https://github.com/albertomartinez10/EcoRoads): team project, a mobile app for electric-vehicle drivers built with React Native, Node.js and MongoDB.

<sub>Most of my work lives in private repositories.</sub>
