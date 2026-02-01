# Adrien Ninet Quiz Funnel

A Next.js quiz funnel that helps users identify their invisible wall and recommends the right solution: Logiaweb, Klime Studio, or Limora.

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Deployment to Vercel

1. Push this entire folder to a GitHub repository
2. Connect the repository to Vercel
3. Set Framework Preset to "Next.js"
4. Set Root Directory to the folder name if needed
5. Deploy

## Project Structure

```
├── app/                    # Next.js App Router
│   ├── page.tsx           # Home page (quiz)
│   ├── results/page.tsx   # Results page
│   └── ...
├── components/
│   ├── quiz/              # Quiz components
│   └── ui/                # UI components (shadcn)
├── content/               # Editable JSON content
│   ├── quiz.json          # Quiz questions
│   ├── results.json       # Result descriptions
│   ├── learning-path.json # Product/solution details
│   └── common.json        # Common text
├── lib/                   # Utilities and types
└── public/                # Static assets (logos)
```

## Quiz Paths

- **Path A (Logiaweb)**: Beginners who lack confidence in skills
- **Path B (Klime Studio)**: Founders who need brand foundation  
- **Path C (Limora)**: Designers dealing with asset fragmentation

## Editing Content

All text can be edited in the `content/` folder JSON files without touching code.
