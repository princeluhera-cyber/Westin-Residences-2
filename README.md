# 3D Scroll-Animated Landing Page

## Quick Start

```bash
tar -xzf scroll-site.tar.gz
cd scroll-site
npm install
npm run dev
```

## Adding Your Frames (CRITICAL STEP)

### Option A — Use the prep script
```bash
node scripts/prep-frames.js /path/to/your/downloaded-images
```
This auto-renames all images → `frame_001.jpg`, `frame_002.jpg`, …

### Option B — Manual
1. Rename your images: `frame_001.jpg`, `frame_002.jpg`, … `frame_060.jpg`
2. Place in `public/frames/`
3. Open `src/components/sections/HeroCanvas.tsx`
4. Change `const FRAME_COUNT = 60` to match your actual count

## Frame Naming Convention
```
public/
└── frames/
    ├── frame_001.jpg
    ├── frame_002.jpg
    ├── frame_003.jpg
    └── ... (up to your FRAME_COUNT)
```

## Customising the Hero Text
Edit `src/components/sections/HeroCanvas.tsx` — look for the `{/* Hero overlay content */}` block.

## Stack
- Next.js 15 · React 19 · TypeScript
- Framer Motion 12 (section reveals, hover states)
- Lenis 1.3 (smooth scroll)
- Tailwind CSS v3
- Geist fonts
- Canvas API frame-sequence engine

## Scroll Behaviour
The hero section is `FRAME_COUNT × 6px` tall.
Adjust the multiplier in `HeroCanvas.tsx` → `style={{ height: \`${FRAME_COUNT * 6}px\` }}`
- `* 4` = faster scroll through sequence
- `* 8` = slower, more cinematic

