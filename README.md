# Prem Kamble — iOS & Flutter developer portfolio

Responsive React + TypeScript + Vite portfolio inspired by the supplied Jack 3D creator specification. Uses Tailwind CSS, Framer Motion, Lucide React and Kanit.

## Run locally

Requires Node.js 20+.

```sh
npm install
npm run dev
```

Open the localhost URL printed by Vite (normally http://localhost:5173).

## Production

```sh
npm run build
npm run preview
```

Deploy `dist` to a static host (Vercel, Netlify, etc.). Vercel framework preset: Vite; build command `npm run build`; output `dist`.

## Customize
- `src/main.tsx`: résumé-based text, project links, experience, contact information and visuals.
- `src/styles.css`: layout, gradient, typography, mobile styles, device artwork.
- `public/Prem-Kamble-Resume.pdf`: downloadable supplied résumé; it includes your phone number and email. Review before publishing.
- `index.html`: title, metadata and Google Fonts.

The hero now uses your supplied photograph (`public/prem-portrait.png`), displayed with a responsive crop. Project visuals remain CSS-based phone concepts and technology tiles so the page does not misrepresent someone else's work. The mockups are conceptual illustrations, not actual screenshots; example earnings are demo values. To use your actual assets, replace the `Phone`/`ProjectVisual` components with your images placed in `public/`. Project repository URLs were not supplied, so GitHub links lead to the profile, not invented repo paths. Kamani links to its known website, not an iOS App Store listing. The résumé describes the iOS version as in development.

## Cinematic hero update
Replace `src/main.tsx` and `src/styles.css`, and add `public/prem-portrait-cutout.webp`. The hero uses the original photograph with a transparent cutout, subtle rim lighting, and a bottom fade. The original portrait is no longer referenced. Swift and Flutter remain in the professional copy and skills, but the floating badges have been removed.

## V4 — Foreground portrait
- Repaired hair-edge contamination in the original transparent portrait, without replacing the photograph.
- Corrected parent stacking contexts: headline behind, portrait in front, navigation and CTA above.
- Increased desktop overlap and adjusted responsive spacing and cool cinematic glow.
- Update `src/main.tsx`, `src/styles.css`, and `public/prem-portrait-cutout.webp` together. No new dependencies.
- Source syntax and image transparency checked; production build and browser layout not verified in this environment.
