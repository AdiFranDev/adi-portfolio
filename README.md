<p align="center">
  <img src="src/app/icon.svg" width="88" alt="Pink and green ribbon, the site's logo">
</p>

<h1 align="center">francisadrian.dev</h1>

<p align="center">
  <b>Algorithms, urban farms, and student institutions, built with the same care.</b><br>
  The portfolio of Francis Adrian Esteban · BS Computer Science · USTP Cagayan de Oro
</p>

<p align="center">
  <a href="https://francisadrian.dev"><b>Visit the site</b></a> ·
  <a href="https://francisadrian.dev/cv.pdf">CV</a> ·
  <a href="https://www.linkedin.com/in/francisadrian-esteban/">LinkedIn</a> ·
  <a href="docs/decisions.md">Decisions</a>
</p>

---

## Two sides, one graph

I live in two worlds. One wears a Computer Science shirt and writes flow algorithms. The other wears a green 4-H shirt and builds urban farms with young people. This site doesn't keep them on separate pages. It draws them as one graph, grown from the same root:

```mermaid
flowchart TB
  E((Empathy))
  E --> I[Initiative]
  E --> A[Action]
  I --> F[Urban farms]
  I --> S[Scholar]
  S --> R[Researcher]
  A --> P[Program Director]
  A --> L[Student-Leader]
  L --> C[Creative Developer]
  S -.- F
  F -.- R
  L -.- P
  P -.- C
  E ==> X((Impact))

  classDef root fill:#012a23,color:#f8f7f3,stroke:#012a23
  classDef academic fill:#f8f7f3,color:#10211c,stroke:#012a23
  classDef community fill:#e7f0ea,color:#10211c,stroke:#3f8a5c
  classDef impact fill:#c32777,color:#ffffff,stroke:#c32777
  class E root
  class I,F,S,R academic
  class A,P,L,C community
  class X impact
```

On the site, this graph is alive. Empathy pops up inside my photo. Little pink "crews" walk out along dotted lines, and each node pops in as a crew arrives. The two sides knit together, everyone walks home, the lines turn solid, and a last crew carries the line down to **Impact**. That's the moment my photo changes from the CS shirt to the 4-H shirt.

## A walk down the page

| | What you'll see |
| --- | --- |
| **Intro** | Small graphs drift together and draw the letters **F · A · E**. Once per visit, and skippable. |
| **Nav** | Hidden over the hero. Scroll past it and a ribbon drops on a string, then vanishes as the bar opens. |
| **Hero** | A line drawing of campus. Keep scrolling and the shirt changes and the scene becomes the farm. |
| **About** | The graph above, then two scholarships, three organizations, five languages, and where I studied. |
| **Experiences** | An agri-tech internship, and the national stage it led to. Every card opens the full story. |
| **Certificates** | Badges that link to the issuer, so anyone can check they're real. |
| **Selected work** | Apps, research and community programs, filterable, each with a detail card and gallery. |
| **Skills** | Drifting rows of tools, skills, and the groups I belong to. Drag them or use the arrow keys. |
| **Moments** | A quiet photo grid. |
| **Contact** | Three ways to reach me, and a form that lands in my inbox. |

Everything respects *reduced motion*: turn it on and you get the finished picture, with no animation.

## The look

| Swatch | Name | Hex | Job |
| --- | --- | --- | --- |
| 🟩 | Deep green | `#012A23` | Leads: text, buttons, lines |
| 🩷 | Ribbon pink | `#C32777` | Accents: Impact, the crews, highlights |
| ⬜ | Pearl | `#F8F7F3` | Ground, with a faint geometric facet texture |

The ribbon logo is two loops: pink for one side, green for the other, tied in the middle.

## Under the hood

Next.js 16 (App Router, Turbopack) · React 19 · TypeScript 6 strict · Tailwind CSS v4 · shadcn on Base UI · Motion · MDX · Resend · Playwright · Vercel

Every choice, and every time I changed my mind, is written down in [`docs/decisions.md`](docs/decisions.md), from D-001 (the stack) to D-021 (why the CV link carries a fingerprint).

## Run it locally

Needs Node 26 and npm.

```bash
npm install
cp .env.example .env.local   # fill in RESEND_API_KEY and CONTACT_TO_EMAIL (server-only)
npm run dev                  # http://localhost:3000
```

| Command | Does |
| --- | --- |
| `npm run dev` | Local dev server |
| `npm run build` | Production build, with type-check |
| `npm run lint` | ESLint (the build doesn't lint, so run this too) |
| `npm run test:e2e` | Playwright checks at 360, 768, 1024 and 1440 px, light and dark |

Without the two environment variables, everything still runs except sending the contact form.

---

### Off the graph

When I'm not tuning flow algorithms or knee-deep in a 4-H garden, I'm protecting a daily Japanese streak on Duolingo and losing arguments with my six cats. They made it onto the site too: scroll all the way to the footer and you'll find them napping in a basket.

---

<p align="center">
  <img src="src/app/icon.svg" width="28" alt=""><br>
  <i>Memento Mori. For a Stoic, mindful life.</i><br>
  Made with love. <br>
  <sub>Tres Mrias</sub><br>
  <sub>Chuaya 💕 Adi</sub>

</p>
