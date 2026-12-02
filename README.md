# ApparelERP

A custom web ERP I built for a garment buying agency. It tracks product samples from intake to shipment, and gives overseas buyers their own catalogue portal.

> This repository is a write-up of the project. The source code, API keys and business data belong to the company and are not published here.

## The problem

The agency had no single system for tracking samples, managing buyers and handling pricing. ApparelERP brought these into one place.

## What it does

- **Sample lifecycle:** intake, tracking, buyer selection, online listing and shipment.
- **Records:** suppliers, buyers, sample assignments, catalogue entries and price sheets.
- **Staff access:** accounts with per-feature permissions, including who may use the paid AI features.
- **Activity log:** a record of staff actions on the admin side.
- **Buyer portal:** buyers sign in and browse the catalogue selected for them.
- **Exports:** branded PowerPoint presentations (front and back photos, buyer logo on the cover) and Excel sheets with the photos embedded.
- **AI tools:** reads garment tags from photos, and turns hanger shots into white-background product images.

## Architecture

```mermaid
flowchart LR
    Staff[Staff ERP web app] --> Auth[Supabase Auth and staff permissions]
    Buyer[Buyer catalogue portal] --> Auth
    Auth --> DB[(Postgres database)]
    Staff --> Store[(Photo storage)]
    Staff --> EF[Edge Functions - Deno]
    EF --> Tag[Claude Haiku: read garment tags]
    EF --> BG[OpenAI image model: background removal]
    Staff --> Exp[In-browser exports: PowerPoint and Excel]
```

AI calls go through server-side edge functions, so API keys never reach the browser. The background-removal step is built so the provider can be swapped.

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | HTML and JavaScript, Canvas API, PptxGenJS, ExcelJS |
| Backend | Supabase: Postgres, Auth, Storage, Edge Functions (Deno, TypeScript) |
| AI | Anthropic Claude Haiku, OpenAI image API |
| Hosting | Netlify |
| Testing | Playwright (Chromium), LibreOffice headless to check exported slides |

## Problems I solved

- **Rotated phone photos in exports:** re-encoded images through a canvas so EXIF orientation is applied.
- **Excel exports showing links instead of pictures:** fetched the image bytes and embedded them in the workbook.
- **SVG buyer logos not rendering in slides:** rasterised them to PNG on a canvas first.
- **Back photos overwriting front photos on bulk import:** matched each photo by row and column, not row alone.
- **Cost of AI image processing:** compared the automated pipeline against doing the same work by hand.

## Security review

I ran a security review of the live system and fixed what it found:

- Database functions for the buyer portal trusted an identity sent by the browser, which could allow account takeover.
- The paid AI endpoints could be called without signing in, which exposed them to cost abuse.
- The photo storage allowed anyone to list its files.
- Privileged database functions had an unsafe search path.
- Leaked-password protection was switched off.

## My role

I was the developer of ApparelERP. I designed, built, deployed and maintained it, and presented it to the company's stakeholders. It ran in production at the company in 2026.

## Build timeline

The source code is in a private repository. The history below comes from the hosting and backend dashboards.

| What | Releases | Dates (2026) |
|---|---|---|
| Backend project created | | 17 Jun |
| AI background-removal function | 34 versions | 26 Jun to 6 Jul |
| Garment tag-reading function | 27 versions | 28 Jun to 6 Jul |
| Database migrations (buyer sessions, staff checks, AI permissions, activity log) | 4 | 6 Jul |
| Production web deploys | 12 | 22 Jun to 6 Jul |

That is more than 60 backend releases in about three weeks. I'm happy to walk through the code and architecture in an interview.

## Screenshots

Not included, because they would show real business data. Screenshots with demo data may be added later.
