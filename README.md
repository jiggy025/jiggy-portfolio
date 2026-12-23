# Jiggy B. Palconit - Software Developer Portfolio

A portfolio that shows each system as it really runs: real screenshots and films, an X-ray that sweeps from a shipped screen to its source as you scroll, and Remotion-engineered films.

## Projects

**Software for real businesses**

1. **JRF System & Story Film:** the company's IT request system, in Spring Boot (Java 17), with a 72-second film.
2. **KenUrban.PH pre-orders:** [fiesta shirt pre-orders](https://kenurban-fiesta-preorder.vercel.app) for a printing shop, in Next.js and Supabase, plus a [point of sale demo](https://kenurban-pos-demo.vercel.app).
3. **Tether:** billing, collections and receipts for a neighborhood internet provider, in Next.js and Supabase.
4. **Race Clock:** [a multi-category race timer](https://race-clock-ten.vercel.app/) that keeps an operator screen and a stage LED wall in step.
5. **MIS Calendar & Viber Alerts:** [a team calendar](https://codexus-calendar.pages.dev) on Supabase that posts the day's visits to Viber.
6. **Rent-a-Box:** [an offline ledger app](https://github.com/jiggy025/rent-a-box-sys) in Flutter and SQLite.

**Personal projects**

7. **Isla:** [a Dynamic Island for Windows](https://github.com/jiggy025/isla), open source, in C# and WPF.
8. **Langga Loan Tracker:** a mobile loan ledger in React Native and Expo.
9. **Tally:** a small native checklist for Windows, in Rust.

### Add a project

In `index.html`, copy a card (`<article class="work-item work-item--card">`) inside a `work-pair` and change its words, picture and `data-keywords` (the filter reads those). Two cards share a row. Films go in `assets/videos`, their still pictures in `assets/images/films`.

## Production Foundation

- **Software Developer at Viajero Motorcycles Inc. (Feb 2026 - Present)**
  - JRF System: Built Job Request Form workflow in Spring Boot (Java 17) bridging legacy Java 7/8 ERP data.
  - Enterprise ERP Maintenance: Polished Java Swing ERP modules, adhering to AutoCloseable session patterns and tuning MySQL performance.

## Architecture & Motion Engineering

- **Motion Engine:** [GSAP ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) for three scroll-linked moments in `js/motion.js` (X-ray curtain sweep, Viajero timeline draw, one media reveal). Native scrolling, nothing pinned.
- **Styling:** Hand-written CSS on Hallmark's Cobalt tokens (`tokens.css`, `base.css`, `hallmark.css`): cool paper, one cobalt signal, keycap buttons and cut-corner panels, set in Familjen Grotesk, IBM Plex Sans and JetBrains Mono. The hero field (`js/field.js`) draws the JRF request flow as an ASCII canvas.
- **Accessibility:** Automatic degradation under `prefers-reduced-motion: reduce`.
- **Hosting:** Optimized for [Vercel](https://vercel.com) with immutable asset caching.
