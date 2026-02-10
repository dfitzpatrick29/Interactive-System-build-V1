# Visual Rule Tests :: System v1

Four distinct sigils demonstrating core interaction principles. Function over form. Brutalist aesthetic with strict constraints.

## System Overview

Four canvas-based tests exploring fundamental interactive behaviors:
1. **Orbital Decay** - particles spiral inward
2. **Magnetic Repulsion** - particles flee from cursor
3. **Resonant Waves** - click generates ripples
4. **Gravity Well** - particles orbit cursor position

## System Laws (Regulatory Measures)

**Color Discipline:**
- Primary: `#ff3300` (red)
- Accent: `#000080` (navy)
- Background: `#0a0a0a` (near-black)
- No more than 3 colors excluding shades

**Interaction Philosophy:**
- Function over form
- Hidden elements require discovery (hover center for triggers)
- Custom cursor with border constraint
- Brutalist structure with symmetry

**Visual Register:**
- Courier New monospace typography
- Grid-based information panels
- Hard 2px borders on all sections
- Metadata displayed as system documentation

## The Four Tests

### Test 1: Orbital Decay
- **Behavior:** Decay
- **Input:** Drag to accelerate
- **Atmosphere:** Motion trails
- **Rule:** Distance from center = collapse speed

### Test 2: Magnetic Repulsion
- **Behavior:** Resist
- **Input:** Drag to repel
- **Atmosphere:** Radial vignette
- **Rule:** Proximity determines force strength

### Test 3: Resonant Waves
- **Behavior:** Pulse
- **Input:** Click to generate waves
- **Atmosphere:** Grid logic symmetry
- **Rule:** Multiple clicks create interference

### Test 4: Gravity Well
- **Behavior:** Orbit
- **Input:** Drag velocity controls orbit speed
- **Atmosphere:** Motion blur trails
- **Rule:** Release initiates spiral return

## Technical Stack

- Single HTML file (no external dependencies)
- Vanilla JavaScript (ES6+)
- HTML5 Canvas (2D context)
- Embedded CSS (no frameworks)

## System Constraints

- Brutalist web design principles
- Message translation over satisfaction
- Discoverable elements (not immediately obvious)
- Strict color palette enforcement
- Custom cursor with visual feedback

## File Structure

```
visual-rule-tests-v1/
├─ index.html          (complete system - single file)
├─ README.md           (this file)
├─ DEPLOY.md           (deployment instructions)
├─ COMMIT-GUIDE.md     (git workflow)
├─ WORKFLOW.md         (build process)
├─ /docs/
│  ├─ decisions.md     (design rationale)
│  └─ critique-notes.md (feedback template)
└─ /process/
   ├─ screenshots/     (visual documentation)
   └─ changelog.md     (version history)
```

## Deploy

Single file deployment via Netlify. No build process required.

```bash
git push origin main
```

Netlify auto-deploys from main branch.

---

**Version:** 1.0 (Regulatory Measures)  
**Last Updated:** February 2026  
**Philosophy:** Function > Form 🕴️