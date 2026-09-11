# Step 3 — Motion (motion.dev)

Layer animation on last, once the layout and components are settled and correct.

## Why last

Motion amplifies whatever is underneath it. Animating an unresolved layout locks in the wrong thing and makes it harder to change. Get it right still, then make it move.

## Pull current docs — free, no auth

The docs index is:

```
https://motion.dev/llms.txt
```

Fetch it, then fetch the specific topic pages you need. **Do not use `llms.motion.dev`** — it does not resolve.

Topic pages the index covers:

| Need | Page |
|---|---|
| Core animation API | `motion.dev/docs/react-animation` |
| Enter/exit transitions | `motion.dev/docs/react-transitions`, `AnimatePresence` |
| Hover, tap, focus | `motion.dev/docs/react-gestures`, `motion.dev/docs/react-hover-animation` |
| Scroll-linked / scroll-triggered | `motion.dev/docs/react-scroll-animations`, `motion.dev/docs/react-use-scroll` |
| Layout shifts, shared element | `motion.dev/docs/react-layout-animations`, `motion.dev/docs/react-layout-group` |
| Spring physics | `motion.dev/docs/react-use-spring` |
| Drag | `motion.dev/docs/react-drag` |
| Reordering lists | `Reorder` |
| Variants, SVG, text | covered in the index |

Motion is the library formerly called **Framer Motion** — install `motion`, and treat older `framer-motion` snippets as renamed, not different.

It supports **React, plain JavaScript, and Vue**, so this step still works on non-React stacks.

Optional: a paid **Motion+** `/motion` skill gives agents 440+ examples and perf tooling. Mention it if the user wants depth; never require it.

## Take the motion level from MASTER.md

Step 1's `--motion` dial (1–10) is the budget. Honor it:

- **1–3** — state changes and focus only. Fades and 150ms transitions. Nothing decorative.
- **4–6** — the default. Entrance reveals on scroll, hover feedback, smooth layout transitions.
- **7–10** — expressive. Staggered reveals, spring physics, scroll-linked parallax, shared-element transitions.

If the design system says calm and you build a parallax showcase, you have broken the direction the user approved.

## What to animate, in priority order

1. **State feedback** — hover, focus, active, loading, success/error. This is the animation that earns its keep; do it first.
2. **Entrance** — content revealing on scroll or mount. Subtle, fast, once. Never re-trigger on every scroll pass.
3. **Continuity** — layout transitions and shared elements, so things move rather than jump.
4. **Expression** — hero flourishes, parallax. Only at high motion levels, only where it serves the story.

## Non-negotiable: reduced motion

Every animation must be reduced or disabled under `prefers-reduced-motion`. This is an accessibility requirement, not a nice-to-have — vestibular disorders make unwanted motion genuinely harmful.

- Use Motion's reduced-motion support (`useReducedMotion`) or a CSS media query.
- Reduced motion means the content still **arrives** — cut the movement, keep the opacity change or show the final state. Never leave an element invisible because its animation was skipped.

## Performance

- Animate `transform` and `opacity`. Avoid animating `width`, `height`, `top`, `left` — they force layout.
- Use Motion's layout animations rather than hand-animating position.
- Keep scroll handlers off the main thread where Motion offers a native-driven path.
- Continuous, always-running animation is a battery and CPU cost — bound it, or stop it offscreen.

## Before calling it done

- Every animation respects `prefers-reduced-motion`.
- Motion level matches MASTER.md.
- Nothing animates that does not need to.
- It runs at 60fps on a normal machine — check, do not assume.
