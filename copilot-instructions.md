---
applyTo: "**"
---

# SOC OPS - Copilot Instructions

## Project Overview

**SOC OPS** is an interactive social bingo game designed to break the ice at networking events. Players mingle with others to find people matching questions on their bingo cards. First to get 5 in a row wins!

Perfect for corporate team-building, conference networking, university mixers, and any event where icebreakers are needed.

---

## 🎨 Design Guide: NEON NETWORK

### Visual Identity

SOC OPS uses the **NEON NETWORK** aesthetic — a bold, energetic design celebrating connection and making networking feel exciting rather than awkward.

#### Color Palette

| Color | Hex | Usage | Purpose |
|-------|-----|-------|---------|
| **Primary Neon** (Cyan) | `#00d9ff` `#0099ff` | Primary buttons, borders, accents | Connection & energy |
| **Accent Neon** (Pink) | `#ff006e` `#ff00ff` | Winning states, excitement | Victory & celebration |
| **Success Neon** (Green) | `#00ff88` `#00cc99` | Marked squares, success | Completion & matching |
| **Background Dark** | `#0f172a` | Page background | Atmosphere & depth |
| **Background Mid** | `#1e1b4b` | Gradient midpoint | Visual interest |
| **Background Deep** | `#0f0f2e` | Gradient endpoint | Subtle variation |
| **Text Primary** | `#f1f5f9` | Main text | High contrast |
| **Text Secondary** | `#cbd5e1` | Secondary text | Readable but subtle |

#### Typography

- **Font**: [Outfit](https://fonts.google.com/specimen/Outfit) (imported via Google Fonts)
- **Weights**: 
  - 400 (regular body text)
  - 600 (semibold accents)
  - 700 (bold headings)
  - 800 (extra bold titles)
- **Usage**:
  - Headings: Bold (700-800) with letter-spacing for impact
  - Body: Regular (400-500) for readability
  - Interactive elements: Semibold (600) for emphasis

#### Visual Effects

**Glassmorphism**
- Semi-transparent backgrounds: `rgba(15, 23, 42, 0.4)` to `rgba(15, 23, 42, 0.8)`
- Backdrop blur: `backdrop-filter: blur(10px)`
- Creates depth and layering

**Neon Glow**
- Outer shadow: `box-shadow: 0 0 20px-60px rgba(color, opacity)`
- Inset shadow: `inset 0 0 20px-30px rgba(color, opacity)`
- Color-matched to element (cyan, pink, or green)
- Intensity increases on hover/active states

**Gradient Backgrounds**
- Body: Linear 135° gradient through three navy tones
- Buttons: 135° gradient between neon colors
- Headings: Text gradient with `background-clip: text`

**Animations**
- `float-in`: Cards fade and slide up on page load (600ms)
- `glow-pulse`: Winning squares pulse with neon light (2s infinite)
- `slide-in`: Header elements appear from left (400ms)
- `bounce`: Celebration emoji bounces in modal (600ms)
- Transitions: All state changes use 150-200ms cubic-bezier easing

### CSS Architecture

#### Utility Classes

**Layout & Spacing** (existing, unchanged)
```css
.flex, .flex-col, .grid, .grid-cols-5
.p-1 through .p-6, .px-*, .py-*
.mb-*, .mx-auto, .gap-1, .space-y-2
```

**Colors (neon-themed)**
```css
.bg-accent          /* Cyan gradient */
.bg-marked          /* Green gradient */
.bg-amber-*         /* Pink/magenta (for alerts) */
.text-green-600     /* Neon green */
.text-amber-500     /* Neon pink */
.text-gray-500      /* Muted slate */
```

**Border & Shadow (neon effects)**
```css
.border             /* Cyan border with opacity */
.border-b           /* Thicker bottom border */
.shadow-sm          /* Subtle neon glow */
.shadow-xl          /* Strong neon glow + inset */
```

#### Component Classes

**Neon Card**
```css
.neon-card {
  background: rgba(15, 23, 42, 0.4);
  border: 2px solid rgba(0, 217, 255, 0.3);
  border-radius: 0.75rem;
  box-shadow: 0 0 20px rgba(0, 217, 255, 0.1), 
              inset 0 0 20px rgba(0, 217, 255, 0.05);
  backdrop-filter: blur(10px);
}

.neon-card:hover {
  border-color: rgba(0, 217, 255, 0.6);
  box-shadow: 0 0 30px rgba(0, 217, 255, 0.3), 
              inset 0 0 30px rgba(0, 217, 255, 0.1);
}
```

**Neon Buttons**

```css
/* Primary: Cyan (most common) */
.btn-neon {
  background: linear-gradient(135deg, #00d9ff, #0099ff);
  color: #0f172a;
  box-shadow: 0 0 20px rgba(0, 217, 255, 0.5);
}
.btn-neon:hover { box-shadow: 0 0 40px rgba(0, 217, 255, 0.8); }
.btn-neon:active { box-shadow: 0 0 60px rgba(0, 217, 255, 1); }

/* Accent: Pink/Magenta (winning states) */
.btn-accent {
  background: linear-gradient(135deg, #ff006e, #ff00ff);
  color: #f1f5f9;
  box-shadow: 0 0 20px rgba(255, 0, 110, 0.5);
}
.btn-accent:hover { box-shadow: 0 0 40px rgba(255, 0, 110, 0.8); }
.btn-accent:active { box-shadow: 0 0 60px rgba(255, 0, 110, 1); }

/* Success: Green (marked/completed) */
.btn-success {
  background: linear-gradient(135deg, #00ff88, #00cc99);
  color: #0f172a;
  box-shadow: 0 0 20px rgba(0, 255, 136, 0.5);
}
.btn-success:hover { box-shadow: 0 0 40px rgba(0, 255, 136, 0.8); }
.btn-success:active { box-shadow: 0 0 60px rgba(0, 255, 136, 1); }
```

**Animations**

```css
/* Float in on page load */
@keyframes float-in {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-float-in { animation: float-in 0.6s ease-out; }

/* Pulsing glow on winning squares */
@keyframes glow-pulse {
  0%, 100% { box-shadow: 0 0 20px rgba(0, 217, 255, 0.4); }
  50% { box-shadow: 0 0 40px rgba(0, 217, 255, 0.8); }
}
.animate-glow-pulse { animation: glow-pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite; }

/* Slide in from left */
@keyframes slide-in {
  from { opacity: 0; transform: translateX(-20px); }
  to { opacity: 1; transform: translateX(0); }
}
.animate-slide-in { animation: slide-in 0.4s ease-out; }
```

### Component Design Patterns

#### Start Screen
- Dark gradient background for atmosphere
- Large gradient text title ("SOC OPS")
- Decorative neon line separator
- `.neon-card` container for instructions
- Bright cyan `.btn-neon` for primary CTA
- Float-in animation on load

**Example:**
```html
<div class="animate-float-in">
  <h1 style="background: linear-gradient(135deg, #00d9ff, #ff006e); 
             -webkit-background-clip: text; 
             -webkit-text-fill-color: transparent;">
    SOC OPS
  </h1>
  <div class="neon-card p-6">
    <!-- Instructions -->
  </div>
  <button class="btn-neon py-4 px-8 font-bold">
    🚀 START GAME
  </button>
</div>
```

#### Game Board
- 5x5 grid with `.gap-2` spacing
- **Unmarked squares**: `.neon-card` (dark with cyan border)
- **Marked squares**: `.btn-success` (bright green gradient)
- **Winning squares**: `.btn-accent` with `.animate-glow-pulse`
- White checkmark (✓) on marked squares for confirmation

**Example:**
```html
<div class="grid grid-cols-5 gap-2 max-w-md">
  {% for square in board %}
    <button class="neon-card text-gray-300">
      {{ square.text }}
    </button>
    <!-- or if marked: -->
    <button class="btn-success font-bold">
      {{ square.text }}
      <span class="absolute top-1 right-1">✓</span>
    </button>
    <!-- or if winning: -->
    <button class="btn-accent animate-glow-pulse font-bold">
      {{ square.text }}
    </button>
  {% endfor %}
</div>
```

#### Bingo Modal
- Full-screen overlay with `.bg-black/50`
- `.neon-card` container with magenta border
- Large animated emoji using bounce animation
- Gradient text for "BINGO!" heading
- Cyan `.btn-neon` for "Keep Playing" button
- Float-in entrance animation

**Example:**
```html
<div class="fixed inset-0 bg-black/50 flex items-center justify-center z-50">
  <div class="neon-card p-8 animate-float-in" 
       style="border: 2px solid #ff006e;">
    <div class="text-6xl animate-bounce">🎉</div>
    <h2 style="background: linear-gradient(135deg, #ff006e, #ff00ff); 
               -webkit-background-clip: text; 
               -webkit-text-fill-color: transparent;">
      BINGO!
    </h2>
    <button class="btn-neon font-bold py-3 px-6">
      🚀 KEEP PLAYING
    </button>
  </div>
</div>
```

### Styling Guidelines for Contributors

**When adding new elements:**

1. **Use neon classes first**
   - `.neon-card` for containers
   - `.btn-neon` / `.btn-accent` / `.btn-success` for buttons
   - Never use `bg-white` or `bg-gray-*` (old neutral colors)

2. **Color matching**
   - Primary actions → `.btn-neon` (cyan)
   - Winning/important states → `.btn-accent` (pink)
   - Success/marked states → `.btn-success` (green)
   - Alerts/warnings → `.bg-amber-*` (pink)

3. **Text colors**
   - Primary text → `.text-white` (#f1f5f9)
   - Secondary text → `.text-gray-500` (#cbd5e1)
   - Neon accents → `.text-green-600` or `.text-amber-500`

4. **Spacing & sizing**
   - Gap between interactive elements: `.gap-2`
   - Padding in cards: `.p-4` to `.p-6`
   - Button padding: `.py-3` to `.py-4`, `.px-6` to `.px-8`

5. **Hover & Active States**
   - All interactive elements must respond to hover
   - Use transitions (`.transition-all`, `.duration-150`)
   - Neon buttons automatically get enhanced glow on hover
   - Add visual feedback (color/glow change)

6. **Animations**
   - Entrance: `.animate-float-in` for cards appearing
   - Loops: `.animate-glow-pulse` for continuous feedback
   - One-time: `.animate-bounce` for celebrations
   - Custom: Use `@keyframes` for complex sequences

7. **Accessibility**
   - High contrast text (bright text on dark background)
   - Clear focus states on interactive elements
   - Maintain existing ARIA labels
   - Test with screen readers

### File Structure

```
app/
├── static/css/
│   └── app.css              # All styling (299 lines)
│       - Variables & imports
│       - Utility classes
│       - Component classes (.neon-card, .btn-*)
│       - Animations & keyframes
│       - Button variants
├── templates/
│   ├── base.html            # Master template (fonts loaded here)
│   └── components/
│       ├── start_screen.html    # Home page (neon design)
│       ├── game_screen.html     # Game container (dark theme)
│       ├── bingo_board.html     # 5x5 grid (neon squares)
│       └── bingo_modal.html     # Win celebration (neon modal)
```

### Performance Considerations

- **CSS-only effects**: No JavaScript animation libraries (better performance)
- **GPU acceleration**: Transforms and opacity use hardware rendering
- **Font loading**: Google Fonts cached after first load
- **Animation smoothness**: 60fps on modern devices (cubic-bezier easing)
- **Mobile-first**: Responsive design works on small screens
- **File size**: Lightweight CSS (no frameworks)

### Accessibility & Contrast

**WCAG AA Compliant:**
- Text contrast: #f1f5f9 (bright) on #0f172a (dark) = 18:1 ratio ✓
- Interactive feedback: Visual, obvious, and immediate
- Semantic HTML: Preserved for screen readers
- ARIA labels: Maintained on all buttons

**Color Usage:**
- Don't rely on color alone for meaning (use text + color)
- Neon accents supported by emoji/icons
- Testing: Check with color blindness simulators

---

## Development Guidelines

### No Simple Browser
Never use the Simple Browser or `open_simple_browser` to preview the application. When running the app, just start it with `uv run uvicorn app.main:app` and verify it's running via curl or terminal logs.

### Running the App
```bash
# Install dependencies
uv sync

# Run development server
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000

# Test if running
curl http://127.0.0.1:8000
```

### CSS Modifications
When updating `app/static/css/app.css`:
1. Extend existing utility classes rather than creating new ones
2. Add new component classes (like `.neon-card`) as needed
3. Use consistent naming: `.btn-*`, `.animate-*`, `.neon-*`
4. Test hover/active states for all interactive elements
5. Verify on mobile (responsive design matters)

### Template Modifications
When updating HTML templates:
1. Maintain the component structure (don't restructure DOM)
2. Use existing utility classes from `app.css`
3. Add new neon classes consistently
4. Keep ARIA labels for accessibility
5. Test the full game flow (start → play → win)

---

## Reference

**Design Theme**: NEON NETWORK
**Primary Font**: Outfit (Google Fonts)
**Color Scheme**: Cyan/Pink/Green neons on dark navy
**Aesthetic**: Modern, energetic, tech-forward
**Target Audience**: Young professionals, tech-forward events, networking mixers

**Key Files**:
- Style source: `app/static/css/app.css`
- Component templates: `app/templates/components/*.html`
- Main layout: `app/templates/base.html`
- Backend: `app/main.py` (FastAPI + Jinja2)

