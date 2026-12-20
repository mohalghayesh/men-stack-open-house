# CSS Guidelines

The biggest shift from “basic” to “professional” comes from consistency, spacing, hierarchy, and restraint—not complicated CSS.

### 1. Use a deliberate color system

Define a small palette with variables:

```css
html {
  --color-primary: #315c52;
  --color-accent: #e59b62;
  --color-background: #faf8f3;
  --color-surface: #ffffff;
  --color-text: #263331;
  --color-muted: #71807c;
  --color-border: #dfe5e1;
}
```

Use one main color, one accent, neutral backgrounds, and readable text. Avoid using many unrelated colors.

### 2. Create a clear spacing system

Professional layouts rarely use random margins.

```css
html {
  --space-xs: 0.375rem;
  --space-sm: 0.75rem;
  --space-md: 1.25rem;
  --space-lg: 2rem;
  --space-xl: 4rem;
}
```

Use generous, predictable spacing between sections, cards, headings, and paragraphs.

### 3. Control the page width

Content that stretches across the entire screen often looks unfinished.

```css
.container {
  width: min(90% - 2rem, 1100px);
  margin-inline: auto;
}
```

This is one of the quickest ways to make a page feel more intentional.

### 4. Use a strong type hierarchy

Make headings, body text, labels, and secondary text visibly different.

```css
body {
  color: var(--color-text);
  font-family: "Inter", sans-serif;
  line-height: 1.6;
}

h1,
h2,
h3 {
  line-height: 1.15;
  letter-spacing: -0.02em;
}

h1 {
  font-size: clamp(2.25rem, 5vw, 4.5rem);
}

h2 {
  font-size: clamp(1.75rem, 3vw, 2.75rem);
}

p {
  max-width: 65ch;
}
```

Good typography often matters more than decorative effects.

### 5. Align everything to a layout system

Use Grid or Flexbox instead of positioning elements manually.

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: var(--space-lg);
}
```

Consistent left edges and shared alignment make a design feel polished.

### 6. Give components consistent shapes

Use the same border-radius, border, and shadow language throughout the site.

```css
.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 1rem;
  box-shadow: 0 0.5rem 1.5rem rgb(38 51 49 / 8%);
  padding: var(--space-lg);
}
```

Avoid giving every element a different radius or shadow.

### 7. Style interactive states

Buttons and links should respond visibly.

```css
.button {
  background: var(--color-primary);
  border: 2px solid var(--color-primary);
  border-radius: 999px;
  color: white;
  cursor: pointer;
  padding: 0.75rem 1.25rem;
  transition: 180ms ease;
}

.button:hover {
  background: transparent;
  color: var(--color-primary);
  transform: translateY(-2px);
}

.button:focus-visible {
  outline: 3px solid var(--color-accent);
  outline-offset: 3px;
}
```

Remember to style `:hover`, `:focus-visible`, `:active`, and disabled states where appropriate.

### 8. Use images intentionally

Images should have consistent proportions and cropping.

```css
.card img {
  aspect-ratio: 4 / 3;
  border-radius: 0.75rem;
  display: block;
  object-fit: cover;
  width: 100%;
}
```

Avoid stretched images, inconsistent heights, and random image sizes.

### 9. Add subtle depth

Professional design often uses very restrained shadows, borders, gradients, and transitions.

```css
.hero {
  background:
    linear-gradient(135deg, rgb(49 92 82 / 95%), rgb(49 92 82 / 75%)),
    url("/images/hero.jpg") center / cover;
}
```

The key word is subtle. Effects should support the content rather than compete with it.

### 10. Make responsive behavior intentional

Do not simply let everything shrink.

```css
.section {
  padding-block: clamp(3rem, 8vw, 7rem);
}

@media (max-width: 700px) {
  .nav-links {
    display: none;
  }

  .hero {
    text-align: center;
  }

  .hero-actions {
    align-items: stretch;
    flex-direction: column;
  }
}
```

Check how the layout behaves at mobile, tablet, and desktop widths.

### 11. Remove browser inconsistencies

Start with a small reset:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body,
h1,
h2,
h3,
p {
  margin: 0;
}

img {
  max-width: 100%;
}

button,
input,
textarea,
select {
  font: inherit;
}
```

### 12. Pay attention to small details

These details frequently separate a polished site from a basic one:

- consistent icon sizes
- aligned form labels
- comfortable input padding
- readable line lengths
- visible focus states
- consistent button heights
- proper empty states
- clear error messages
- subtle hover transitions
- no accidental horizontal scrolling
- enough contrast between text and backgrounds

A useful rule of thumb:

> Professional CSS makes the page feel calm, aligned, readable, and predictable.

If you only focus on five things, focus on:

1. A restrained color palette  
2. Consistent spacing  
3. Strong typography  
4. A centered max-width layout  
5. Thoughtful interactive states
