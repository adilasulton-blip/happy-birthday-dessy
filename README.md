# Happy Birthday, Dessy ❤️

A personalized birthday surprise for Dessy, adapted from the original interactive Next.js experience.

## What's personalized
- Recipient name changed to Dessy.
- The interactive intro now uses birthday wording.
- The 3D memory gallery uses the 10 photos supplied for this project.
- Original background music (`public/pretty.mp3`) is preserved.
- A romantic birthday message appears with the photo gallery.

## Run locally
Requires Node.js 18 or newer.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Deploy
Push this project to a GitHub repository and import it into Vercel. Vercel detects Next.js automatically.

## Customize
- Photos: `public/1.webp` through `public/10.webp`
- Music: `public/pretty.mp3`
- Main greeting and gallery message: `app/page.tsx`
- Intro animation text: `components/InteractionFlow.tsx`
