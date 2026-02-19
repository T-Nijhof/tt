## TT (web app)

TT is a screenshot-to-stats fitness web app:
- Upload workout screenshots from other apps (Strava / Apple Health / Strong / Hevy)
- TT runs OCR (currently **Tesseract.js**) and extracts cardio or strength data
- The original screenshot is always kept as **proof**

## Getting Started

### Run locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000` and use the **Upload** button on the home screen.

### What happens on upload?
- `POST /api/upload` stores the screenshot in `.data/uploads/` and runs OCR.
- The UI displays:
  - the screenshot (proof) via `GET /api/images/[id]`
  - extracted stats (cardio or strength) and computed totals

### Database (optional right now)
Prisma schema lives in `prisma/schema.prisma`. The app doesn’t persist uploads to Postgres yet, but the schema is ready.

- Set `DATABASE_URL` in `.env` if you want to run Prisma commands.
- Generate Prisma Client:

```bash
npm run prisma:generate
```

## Deploy (find it online)

The simplest way is Vercel:
- Push this repo to GitHub
- Import it in Vercel
- Deploy to get a public URL (e.g. `https://tt-....vercel.app`)
