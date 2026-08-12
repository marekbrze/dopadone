# Plan: Mobile Accessibility + Responsive Design

## Summary

Adapting the app to accessibility (a11y) principles and responsive design with a vertical-accordion layout on mobile.

---

## Files to change

| File | Status | Description |
|------|--------|-------------|
| `src/App.tsx` | Change | Accordion state, ARIA attributes |
| `src/App.css` | Change | Media queries, accordion and overlay styles |
| `src/components/TaskDetailPanel.tsx` | Change | Mobile overlay handling (optional) |

---

## Parameters

- **Breakpoint:** 768px (md)
- **Default on mobile:** First column (Subareas) expanded
- **Detail panel:** Full-screen overlay on mobile

---

## PART 1: Accordion state and logic (App.tsx)

### 1.1 New state

```tsx
const [expandedColumns, setExpandedColumns] = useState<Set<string>>(
  new Set(['lifters']) // first column expanded by default
);

const toggleColumn = (id: string) => {
  setExpandedColumns(prev => {
    const next = new Set(prev);
    next.has(id) ? next.delete(id) : next.add(id);
    return next;
  });
};
```

### 1.2 Column structure with ARIA

```tsx
<section 
  className={`column ${expandedColumns.has('lifters') ? 'expanded' : ''}`}
  id="column-lifters"
>
  <div
    className="column-header"
    role="button"
    tabIndex={0}
    aria-expanded={expandedColumns.has('lifters')}
    aria-controls="column-body-lifters"
    onClick={() => toggleColumn('lifters')}
    onKeyDown={e => { 
      if (e.key === 'Enter' || e.key === ' ') {
        e.preventDefault();
        toggleColumn('lifters');
      }
    }}
  >
    <h2>Subareas</h2>
    <button onClick={e => { e.stopPropagation(); setModal('lifter'); }}>+</button>
  </div>
  <div 
    className="column-body" 
    id="column-body-lifters" 
    role="region"
    aria-labelledby="column-header-lifters"
  >
    {/* content */}
  </div>
</section>
```

### 1.3 Column IDs

| Column | ID |
|---------|-----|
| Subareas | `lifters` |
| Projects | `projects` |
| Tasks | `tasks` |

---

## PART 2: CSS - Media queries (App.css)

### 2.1 Mobile accordion (<768px)

```css
@media (max-width: 767px) {
  .columns {
    display: flex;
    flex-direction: column;
    overflow-y: auto;
  }

  .column {
    border-right: none;
    border-bottom: 1px solid var(--border-light);
  }

  /* Clickable header */
  .column-header {
    cursor: pointer;
    user-select: none;
    position: relative;
  }

  /* Expand arrow */
  .column-header::after {
    content: '▾';
    margin-left: auto;
    padding-left: 8px;
    font-size: 12px;
    color: var(--text-faint);
    transition: transform 0.2s ease;
  }

  .column.expanded .column-header::after {
    transform: rotate(180deg);
  }

  /* + button above ::after */
  .column-header button {
    position: relative;
    z-index: 1;
  }

  /* Collapsed body */
  .column-body {
    display: none;
    max-height: 0;
    overflow: hidden;
  }

  /* Expanded body */
  .column.expanded .column-body {
    display: block;
    max-height: 50vh;
    overflow-y: auto;
  }

  /* Header on mobile */
  .app-header {
    padding: 0 12px;
    height: 48px;
  }

  .logo {
    font-size: 12px;
    margin-right: 12px;
  }

  .area-tab {
    padding: 14px 12px 12px;
    font-size: 12px;
  }

  /* Settings button - icon only */
  .settings-btn {
    padding: 5px 8px;
    font-size: 0;
  }
  .settings-btn::before {
    content: '⚙';
    font-size: 14px;
  }

  /* Detail panel - overlay */
  .task-detail-panel {
    position: fixed;
    inset: 0;
    z-index: 100;
    max-width: 100%;
    height: 100%;
    border-left: none;
    animation: slideIn 0.2s ease;
  }

  @keyframes slideIn {
    from { transform: translateX(100%); }
    to { transform: translateX(0); }
  }

  .task-detail-panel .detail-header {
    position: sticky;
    top: 0;
    background: var(--surface);
    z-index: 1;
  }

  /* ItemDetailPanel also as overlay */
  .item-detail-panel {
    position: fixed;
    inset: 0;
    z-index: 100;
    max-width: 100%;
    height: 100%;
    border-left: none;
  }
}
```

### 2.2 Desktop (>=768px) - current styles

```css
@media (min-width: 768px) {
  .columns {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    transition: grid-template-columns 0.25s ease;
  }

  .columns.panel-open {
    grid-template-columns: 1fr 1fr 1fr 300px;
  }

  /* ... rest of current styles */
}
```

---

## PART 3: Detail panel as overlay

### 3.1 TaskDetailPanel

On mobile the panel covers the whole screen:
- `position: fixed; inset: 0; z-index: 100`
- Enter animation: `slideIn` (from the right)
- Sticky header with a close button

### 3.2 ARIA for the overlay

```tsx
<div
  className="task-detail-panel"
  role="dialog"
  aria-modal="true"
  aria-labelledby="detail-title"
>
  {/* content */}
</div>
```

### 3.3 ItemDetailPanel

Likewise - an overlay on mobile for editing subareas/projects.

---

## PART 4: Accessibility checklist

### Column headers
- [x] `aria-expanded="true/false"` on `.column-header`
- [x] `aria-controls="column-body-{id}"` pointing to the body ID
- [x] `role="button"` on headers (they aren't `<button>`)
- [x] `tabIndex={0}` for keyboard focus
- [x] `onKeyDown` - Enter and Space toggle the state

### Column bodies
- [x] `role="region"` on `.column-body`
- [x] Unique `id` to link with `aria-controls`
- [x] `aria-labelledby` pointing to the header

### Overlay panel
- [x] `role="dialog"` on the panel
- [x] `aria-modal="true"` - blocks interaction with the background
- [x] `aria-labelledby` - the panel title
- [x] Focus trap (optional - React has no native one)
- [x] Escape closes the panel

### General
- [x] Visible focus indicator (outline)
- [x] Touch targets min. 44x44px
- [x] Color contrast meets WCAG AA (already OK in current styles)

---

## PART 5: Header adjustments on mobile

| Element | Change |
|---------|--------|
| `.app-header` | padding: 0 12px, height: 48px |
| `.logo` | font-size: 12px |
| `.area-tabs` | overflow-x: auto (touch scroll) |
| `.area-tab` | padding: 14px 12px 12px, font-size: 12px |
| `.settings-btn` | icon ⚙ only, text hidden |

---

## Implementation order

1. **`src/App.css`** - media queries for accordion and overlay
2. **`src/App.tsx`** - `expandedColumns` state, `toggleColumn`, ARIA on headers
3. **Manual tests** - mobile view in DevTools
4. **Optional: ItemDetailPanel** - overlay on mobile
5. **Accessibility tests** - keyboard, screen reader

---

## Estimated time

2-3 hours of work
