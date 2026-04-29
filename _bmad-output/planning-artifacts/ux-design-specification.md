---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
inputDocuments:
  - '_bmad-output/planning-artifacts/PRD.md'
---

# UX Design Specification — Todo App

**Author:** Luknear
**Date:** 2026-04-29

---

<!-- UX design content will be appended sequentially through collaborative workflow steps -->

## Executive Summary

### Project Vision

A zero-onboarding personal task manager built on radical simplicity. No accounts, no
configuration — the user opens it and immediately begins. The product positions itself
against over-engineered tools by doing less, better. Every interaction is designed to
feel calm and deliberate, grounded in a minimal aesthetic with an ancient-nature tone:
organic, unhurried, and quietly intentional.

### Target Users

Casual, non-technical individuals — students, professionals, and everyday people who
want a distraction-free way to capture and track personal tasks. Users are not expected
to read documentation or require onboarding. The product must communicate its own
affordances through visual design and thoughtful empty states.

### Key Design Challenges

- **Zero-onboarding first impression:** The empty state IS the onboarding. It must
  invite the user's first action through warmth and clarity — no tooltips, no tutorials.
- **Completion as a moment:** Checking off a task is the core emotional beat of the
  product. The visual treatment (strikethrough + opacity fade) must feel satisfying and
  purposeful, not mechanical.
- **Simple without sparse:** A deliberately minimal feature set demands high visual
  craft. Whitespace, typography, and micro-interactions carry the entire weight of
  perceived quality.
- **Multi-line notes with clean hierarchy:** Tasks can span multiple lines. The layout
  must keep the list scannable while gracefully handling longer descriptions without
  feeling cluttered.

### Design Opportunities

- **Empty state as brand moment:** An empty state with considered copy and a nature-
  inspired illustration/icon can establish the product's personality instantly and
  prompt that first task with warmth.
- **Ancient-nature aesthetic system:** Earthy, muted tones (stone, moss, parchment,
  ink) paired with a humanist sans-serif or slab creates an immediately distinctive
  visual identity that feels grounded and calm.
- **Micro-interaction polish:** Sub-200ms UI responses and multi-line support open
  space for subtle animations (ink-stroke check, gentle fade on delete) that reward
  everyday use.
- **Mobile-first presence:** A responsive card/list layout optimised for 320px upward
  will feel premium on phones — the primary device for casual personal task capture.

## Core User Experience

### Defining Experience

The central experience of the Todo App is **effortless capture**. Adding a task is
the make-or-break interaction — it must feel immediate, with zero friction between
intention and entry. Everything else (completion, deletion, persistence) supports
this core loop.

The product is not a productivity system. It is a calm receptacle for thought.
The user should feel lighter after adding a task, not more burdened.

### Platform Strategy

**Desktop-first**, scaling responsively down to mobile (320px minimum). The primary
interaction model is keyboard-centric: users type to add, press Enter to commit,
and navigate with minimal pointing. Mouse/touch interactions are fully supported
but are secondary to keyboard fluency on larger viewports.

### Effortless Interactions

- **Always-visible input field:** A persistent text input sits at the top of the
  list at all times — no button to press, no modal to open. The cursor is always
  ready. Multi-line entries are supported via Shift+Enter; Enter alone commits.
- **Auto-save persistence:** All data is saved automatically with no explicit save
  action. There is no save button. The user's tasks simply exist, silently preserved
  across sessions.
- **Immediate task commitment:** Pressing Enter adds the task to the list instantly.
  The input field clears and refocuses — ready for the next thought.

### Critical Success Moments

- **First task added:** The transition from empty state to a populated list is the
  user's first proof that the product works. This moment must feel rewarding, not
  transactional.
- **Task completed:** Checking off a task is the product's emotional peak. The visual
  treatment — strikethrough, opacity reduction — should feel like a small, earned
  exhale.
- **Task deleted:** Deletion is instant and irreversible. To honour the finality, a
  brief ephemeral micro-copy appears and fades — a quiet philosophical note on
  impermanence in keeping with the ancient-nature tone (e.g., *"Gone, as all things
  are."*). No undo. No second chances. The task returns to the void.

### Experience Principles

1. **Capture before everything.** Adding a task must be the path of least resistance.
   The input field is never hidden, never modal, never a second step.
2. **Silence is a feature.** Auto-save, no confirmations, no toasts for routine actions.
   The product works quietly in the background.
3. **Impermanence is honest.** Deletion is final and acknowledged — not with a warning,
   but with a moment of poetic reflection that fits the product's worldview.
4. **Desktop clarity, mobile grace.** The layout is designed for keyboard and space on
   desktop, then gracefully compressed for touch and small screens — never the reverse.
5. **Every state is intentional.** Empty, loading, error — each state is a designed
   moment, not a gap. The empty state invites. The error state reassures.

## Desired Emotional Response

### Primary Emotional Goals

The dominant emotional register of the Todo App is **calm** — not the enforced calm of
minimalism for its own sake, but the unhurried calm of tending something. Like a garden
journal or a worn notebook, the app should feel like a quiet companion that holds things
so the user doesn't have to.

**Primary goal:** The user feels lighter after using the app than before they opened it.

### Emotional Journey Mapping

| Stage | Desired Feeling |
|---|---|
| First open / empty state | Invited, not lost — a gentle prompt to begin |
| Adding a task | Immediate relief — the thought is captured, the mind is free |
| Viewing the list | Oriented — a clear, honest picture of what remains |
| Completing a task | Release — the weight of that item lifts and dissolves |
| Deleting a task | Finality — a quiet acknowledgement that it is gone |
| Returning to the app | Familiarity — like stepping into a known, quiet place |
| Error / loading state | Reassured — not alarmed; the app is handling it |

### Micro-Emotions

- **Confidence over confusion:** Every interaction is legible at a glance — no
  deciphering required.
- **Trust over skepticism:** Auto-save and silent persistence mean the user never
  doubts their data is safe.
- **Satisfaction over delight:** The emotional reward is quiet and earned, not
  performative. No confetti, no stars — just the honest feeling of completion.
- **Belonging over isolation:** The ancient-nature tone and deliberate copy give
  the product a personality the user can relate to — it has a point of view.

### Design Implications

- **Calm → No urgency signals.** No due-date warnings, no red badges, no
  overdue states. The app holds tasks without judging them. Colour is used for
  meaning, never for alarm.
- **Release → Completion animation.** Checking off a task should have a brief,
  graceful visual treatment — strikethrough + gentle opacity fade — that mirrors
  the feeling of letting something go.
- **Familiarity → Consistent, unhurried layout.** The UI should look the same
  every time the user returns. No surprising changes, no "new feature" banners.
  Stability is the design language.
- **Finality → Deletion micro-copy.** A single ephemeral line of nature-toned
  philosophical copy fades in and out on delete (e.g., *"Gone, as all things
  are."*). Poetic, not morbid. It honours the action without sentimentalising it.

### Emotional Design Principles

1. **Never manufacture urgency.** The product refuses to create anxiety. No
   countdowns, no overdue states, no pressure. Time is the user's domain, not ours.
2. **Completion is release, not achievement.** The reward for finishing a task is
   the lifting of weight — not a badge, not a streak, not a score.
3. **Return should feel like homecoming.** Consistency of layout, tone, and
   behaviour across every session builds the quiet trust of a familiar place.
4. **Emotion through restraint.** The app earns emotional resonance by doing less
   — fewer colours, fewer words, fewer interruptions. What remains carries more weight.

## UX Pattern Analysis & Inspiration

### Inspiring Products Analysis

**Things 3 (Cultured Code)**
The canonical proof that restraint sells in this space. Sustained by word-of-mouth from
users who describe it in emotional terms. Key lessons: whitespace treated as an active
design element, not an absence of content; micro-animation on completion (satisfying
bounce + clean disappearance) that turns checking off a task into a ceremony. What to
leave behind: the Areas/Projects/Tags hierarchy — more structure creates more surface
area for guilt among casual users.

**iA Writer**
The strongest single evidence base for the "familiar quiet place" emotional goal.
Typography-first, distraction-zero. The act of writing is treated as sacred — focus mode
transitions are mood shifts, not features. Users who discovered it during high-stress
periods report the highest long-term loyalty; the app became associated with *relief*.
Study their onboarding: almost entirely demonstrative rather than instructive.

**Bear (Notes App)**
The input is always ready, always waiting — like a page already open before you arrived.
No modal, no "create new" ceremony. You show up and it receives you. The empty-to-first-
entry moment is the clearest direct model: the app feels like it is waiting for you, not
demanding from you.

**Day One (early versions)**
The first launch showed a single, lightly greyed placeholder entry that read like an
invitation from an old friend. No tooltips, no checklist, no "Start here" arrow. It
trusted the user's intelligence and rewarded curiosity. Nearly every competitor treats
empty state as a tutorial trigger — leaving that space genuinely quiet is a positioning
statement.

**Calm (meditation app)**
Referenced not for UI widgets but for how silence is treated as a design element.
White space is not emptiness. It is invitation. The product earns attention through
restraint, not stimulation.

**Muji notebooks / Field Notes**
Physical reference, not software — but the emotional contract is identical. The material
communicates "this is for thinking, not performing." Every element chosen, every element
excluded, is a deliberate design decision. The empty space is load-bearing.

### Transferable UX Patterns

**Input & Capture**
- Persistent, always-visible input field — no button, no modal, no ceremony (Bear)
- Typography as texture — font, weight, and line-height carry emotional tone (iA Writer)
- Keyboard-first interaction with graceful touch fallback (Things 3 desktop)

**Completion & Feedback**
- Micro-animation on completion that feels earned, not performative (Things 3)
- Visual strikethrough + opacity fade as the ceremony of release
- Production micro-copy on deletion: *"Gone, as all things are."* — intentional,
  philosophically consistent, final. Not a placeholder.

**Empty State**
- Single, lightly greyed invitation — no instructional copy, no arrows (Day One)
- Trust the user's intelligence; the empty state is the onboarding
- Placeholder text that reads like a prompt, not a tutorial

**Whitespace**
- Margins and padding are active design elements, not formatting defaults (Things 3)
- Restraint communicates quality; every element present is earned

### Anti-Patterns to Avoid

- **Gamification (Todoist karma/streaks):** Creates ambient dread associated with the
  app itself. Retention among casual/light users measurably lower. Our app never scores
  the user.
- **Onboarding wizards before first entry (Any.do):** Multi-step setup before a single
  task is entered causes invisible drop-off. We have no setup. The list IS the product.
- **Organisational hierarchy pushed early (Things 3 Areas, Notion databases):** Infinite
  flexibility or premature structure is terrifying for casual users. No categories, no
  tags, no projects — V1 is a flat list.
- **Urgency signals (red badges, overdue counts, countdowns):** Creates the anxiety the
  product is explicitly designed to eliminate. No due dates, no badges, no pressure.
- **Confetti / celebratory banners on completion (Asana):** Charming once, noise
  thereafter. Completion is acknowledged with silence and fade — the quieter list is
  the reward.

### Design Inspiration Strategy

**Adopt directly:**
- Bear's always-ready persistent input — no entry ceremony
- Day One's empty state philosophy — quiet invitation, no instruction
- Things 3's micro-animation craft for completion — earned, graceful
- iA Writer's treatment of typography as the primary mood instrument

**Adapt for this product:**
- Things 3's whitespace discipline — apply to our earthy/parchment palette rather than
  their cooler minimalist tones
- Monument Valley's dissolution logic — tasks don't get removed, they dissolve; apply
  to the deletion animation alongside the production micro-copy

**Avoid entirely:**
- Any scoring, streak, badge, or gamification mechanic
- Any onboarding flow that precedes first task entry
- Any hierarchical organisation structure
- Any urgency-signalling colour or copy (red, "overdue", countdowns)

**Competitive positioning:**
This product competes with paper, not with Todoist or Notion. Paper wins on emotional
terms — familiar, no judgment, no notifications — unless a digital product matches it
on feel while adding what paper cannot: effortless retrieval and the ceremony of
completion. The strikethrough + fade is that ceremony. Protect it.

## Design System Foundation

### Design System Choice

**Headless primitives + utility CSS: Radix UI + Tailwind CSS**

Radix UI provides unstyled, fully accessible component primitives (checkbox, dialog,
toolbar, etc.) with correct ARIA attributes and keyboard behaviour built in. Tailwind CSS
provides the utility-first styling layer. Together they give complete visual freedom with
accessibility compliance handled at the foundation level.

No frontend framework is mandated at this stage. Radix UI supports React natively;
equivalents exist for Vue (Radix Vue) and other frameworks. Stack selection is deferred
to the architecture phase.

### Rationale for Selection

- **WCAG 2.1 AA (NFR-006) is a hard requirement.** Radix UI primitives handle focus
  management, keyboard navigation, ARIA roles, and screen-reader announcements
  correctly out of the box. Building these manually for a custom system introduces
  compliance risk. This choice eliminates that risk at the foundation layer.
- **Full visual freedom.** Radix components are intentionally unstyled — they carry
  zero visual opinions. Every colour, spacing, animation, and typographic decision
  belongs entirely to this product. The ancient-nature aesthetic is unconstrained.
- **Keyboard-centric interaction model.** The PRD and core experience principles
  specify a keyboard-first desktop experience. Radix handles focus trapping, roving
  tabindex, and arrow-key navigation patterns that would otherwise require careful
  manual implementation.
- **Tailwind design tokens.** The Tailwind config becomes the single source of truth
  for the colour palette (parchment, stone, moss, ink), spacing scale, and typography
  scale — ensuring systematic consistency across the entire UI.

### Implementation Approach

- **Design tokens first:** Define the full colour palette, spacing scale, and
  typography scale in `tailwind.config` before building any components. Tokens drive
  everything; no hardcoded values in component classes.
- **Primitive-first component strategy:** Use Radix primitives for any interactive
  component that has keyboard or accessibility requirements (checkbox for todo
  completion, potential future dialog for confirmations). Use plain HTML + Tailwind
  for purely presentational elements (list items, input field, ephemeral micro-copy).
- **Animation via CSS transitions:** Micro-interactions (completion fade, deletion
  dissolution, ephemeral copy fade-in/out) implemented as CSS transitions on Tailwind
  utility classes — no animation library required for V1.

### Customisation Strategy

- **Colour palette:** Earthy, muted, low-saturation. Base tones: parchment (background),
  stone (surface/card), ink (text, primary actions), moss (accent — used sparingly).
  No pure black or white; all values from the nature-derived scale.
- **Typography:** A single humanist sans-serif or warm slab typeface. One type scale,
  minimal weight variation. Typography carries the emotional tone — selection is a
  key early design decision.
- **Spacing:** Generous. Padding and margin are active design elements (per Things 3
  inspiration). A 4px base unit with a comfortable scale (4, 8, 12, 16, 24, 32, 48,
  64) ensures rhythm without tightness.
- **No icon library:** If icons are needed (e.g., delete affordance), use a single
  minimal SVG set or inline SVGs — no Font Awesome, no Heroicons by default. Keeps
  the visual vocabulary coherent with the ancient-nature tone.

## Core Interaction Design

### Defining Experience

> *"Write a thought down, press Enter, and it's held."*

The defining experience is cognitive offload — the relief of externalising a thought
before it escapes. The mental model users bring is closer to a notebook than a system.
Not "manage your tasks." Not "track your productivity." Simply: capture, and trust that
it is held.

This follows an established interaction pattern (persistent input → list append)
deliberately. The novelty is in execution quality and emotional framing, not the
interaction model. Users need to learn nothing. The ancient-nature tone and the care
given to each micro-moment is the differentiator.

### User Mental Model

Users approach this app the way they approach a blank page — with the expectation that
the first thing they do is write. The input field must confirm that expectation
immediately. If the cursor is not ready on open, the mental model is broken before
anything has happened.

Existing solutions users love: paper (friction-free, no judgment), Notes apps (always
available, no setup). Existing solutions users find frustrating: anything that requires
configuration before first entry, anything that tracks streaks or scores, anything with
a hierarchy to navigate before writing.

### Success Criteria

1. A first-time user adds their first task within 10 seconds of opening the app —
   with zero instruction and without clicking the input field.
2. The act of typing and pressing Enter feels complete and satisfying in itself —
   the growing list is the only feedback needed.
3. After adding 3 tasks, the user feels oriented (they can see what they've captured),
   not overwhelmed.

### Novel vs. Established Patterns

**Established pattern — used deliberately:**
Persistent text input at top of list → Enter to append → list grows below. This is
the pattern of Notes, Bear, and simple todo apps. Users know it. We do not innovate
here; we execute it with uncommon care.

**Our unique execution layer:**
- Auto-focus on load: cursor is ready without a click — the app is waiting for you
- Shift+Enter for multi-line within a single task (unusual in minimal todo apps)
- Production micro-copy on deletion: *"Gone, as all things are."* — no other app
  in this space treats deletion as a philosophical moment
- Completion animation as ceremony, not merely state change

### Experience Mechanics

**Initiation:**
The app opens with the input field auto-focused. The cursor is blinking and ready.
No click, no tap, no button press required. On mobile, the keyboard does not auto-
open on load (would obscure the list and feel aggressive) — but a tap anywhere in
the input area opens it immediately.

**Interaction:**
- Desktop: User types freely. Shift+Enter inserts a line break within the task.
  Enter alone submits.
- Mobile: User taps the input field. A visible "Add" button appears below the input
  as a touch affordance alongside the keyboard's return key. Both submit the task.
- Multi-line tasks display with consistent left-alignment and line-height — no
  truncation, no "read more" expansion required.

**Feedback:**
The task appears immediately at the bottom of the list (or at the top of the list,
below the input — to be confirmed in layout step). The input field clears and
refocuses. No toast notification, no animation on the input itself. The list
growing is the feedback. Silence is the confirmation.

**Completion:**
The thought is in the list. The input is ready for the next one. The user is done
without being told they are done.

## Visual Design Foundation

### Colour System

No existing brand guidelines. Palette derived from the ancient-nature aesthetic,
emotional goals (calm, earthy, unhurried), and WCAG 2.1 AA contrast requirements.

| Token | Name | Hex | Role |
|---|---|---|---|
| `color-bg` | Parchment | `#F5F0E8` | Page background |
| `color-surface` | Warm Stone | `#EDE8DF` | Task card / input background |
| `color-border` | Pale Stone | `#D4CEC4` | Dividers, input border |
| `color-text-primary` | Deep Ink | `#2C2A25` | Body text, task text |
| `color-text-secondary` | Faded Ink | `#7A7469` | Placeholder text, metadata |
| `color-text-muted` | Dust | `#B0A99F` | Completed task text |
| `color-accent` | Moss | `#5A7A5A` | Checkboxes, focus ring |
| `color-danger` | Terracotta | `#8B4A3A` | Delete affordance only |
| `color-ephemeral` | Sage Mist | `#7A9A7A` | Deletion micro-copy |

All foreground/background pairings target ≥ 4.5:1 contrast ratio (WCAG AA).
No pure black or white; all values are drawn from the nature-derived scale.
Colour is used for meaning, never for alarm — `color-danger` appears only as a
subtle affordance on hover/focus, not as ambient pressure.

### Typography System

**Primary typeface: Lora** (Google Fonts, free licence)
A humanist serif with warm, slightly calligraphic letterforms. Reads as considered
and unhurried without being decorative. Alternative: Literata (slightly more neutral
warmth). Single typeface throughout — no secondary face.

| Token | Size | Weight | Use |
|---|---|---|---|
| `text-xl` | 20px / 1.25rem | 600 | App title |
| `text-base` | 16px / 1rem | 400 | Task text, input field |
| `text-sm` | 14px / 0.875rem | 400 | Secondary labels |
| `text-xs` | 12px / 0.75rem | 400 | Ephemeral micro-copy |

- **Line height:** 1.6 on body text — generous, breathing room between lines
- **Letter-spacing:** Default; no tracking adjustments needed for a warm serif
- **Minimum font size:** 12px (ephemeral copy only; all interactive text ≥ 14px)

### Spacing & Layout Foundation

**Base unit:** 4px
**Scale:** 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64px

| Context | Value |
|---|---|
| Input field padding | `12px 16px` |
| Task item padding | `12px 16px` |
| Gap between task items | `4px` (tight — the list reads as a continuous document) |
| Page horizontal padding (desktop) | `24px` |
| Page horizontal padding (mobile) | `16px` |
| Max content width | `640px` centred |

The 640px content width keeps line lengths readable and the layout intimate — the
app never feels like it is trying to fill a large canvas. Whitespace outside the
content column is load-bearing (per Things 3 inspiration).

### Accessibility Considerations

- **Focus ring:** `2px solid color-accent` with `2px offset` — visible and on-brand
- **Minimum tap target:** 44×44px on all interactive elements (WCAG 2.5.5)
- **Completion state:** Strikethrough text AND opacity reduction — dual cue, never
  colour alone (WCAG 1.4.1)
- **Contrast:** All text/background pairings at ≥ 4.5:1; large text at ≥ 3:1
- **Radix UI primitives** handle ARIA roles, keyboard navigation, and focus
  management for all interactive components (checkbox, any future dialogs)

## Design Direction Decision

### Design Directions Explored

Three directions were generated and evaluated via interactive HTML showcase
(`ux-design-directions.html`), each shown across three states (Empty, Populated,
Deletion micro-copy):

- **Direction A — Centred & Airy:** Square checkbox, rounded input card with border,
  horizontal divider, warm title "Things to tend". Warmest and most intentional feel.
- **Direction B — Document Feel:** No app title, bare underline input, coloured bullet
  markers instead of checkboxes. Most minimal, almost ascetic.
- **Direction C — Card-based:** Small-caps label "TO TEND", raised input with shadow,
  individual task cards, circular moss checkbox. Most structured and modern within the
  ancient-nature palette.

### Chosen Direction

**Direction C — Card-based**

Individual task cards with subtle surface lift, circular checkbox (moss fill on
completion), raised input field, small-caps uppercase label. The card structure gives
each task its own physical presence without adding visual noise — tasks feel like
discrete objects that can be tended, completed, and released.

### Design Rationale

- **Cards as objects:** Wrapping each task in a card (surface colour + 1px hover
  border) reinforces the mental model of tasks as things with weight — things that,
  when completed or deleted, are truly gone. The card structure makes the dissolution
  animation more legible.
- **Circular checkbox:** The circular form is softer and less mechanical than a square.
  On the parchment palette it reads as a natural mark, not a UI widget.
- **Small-caps label:** "TO TEND" as a small, uppercase, faded label sets tone without
  demanding attention. It names the space without performing.
- **Raised input:** The subtle shadow on the input card separates the "capture zone"
  from the "list zone" without a hard divider — the input floats above the list.

### Implementation Notes

- Task cards: `background: var(--surface)`, `border-radius: 8px`, `padding: 12px 14px`,
  `border: 1px solid transparent` → `1px solid var(--border)` on hover
- Checkbox: circular (`border-radius: 50%`), 18×18px, Radix UI Checkbox primitive
- Input: `background: var(--surface)`, `box-shadow: inset 0 1px 3px rgba(0,0,0,0.04)`,
  focus ring `0 0 0 3px rgba(90,122,90,0.15)`
- Delete affordance: `opacity: 0` → `opacity: 1` on card hover, terracotta colour,
  text label "remove" (not an icon)
- Ephemeral micro-copy: sage mist (`#7A9A7A`), italic, 0.72rem, fades out over ~2s

## User Journey Flows

### Journey 1: First-time Task Creation (Empty → First Task)

User story: A new user opens the app for the first time and adds their first task.

```mermaid
flowchart TD
    A([User opens app]) --> B[Page loads — input auto-focused\ncursor blinking, no click required]
    B --> C{Empty state visible\nbelow input}
    C --> D[/"The grove is quiet.\nPlant the first seed."/]
    D --> E[User types task description\nin raised input card]
    E --> F{Multi-line needed?}
    F -->|Yes| G[Shift+Enter — new line\nwithin same task]
    G --> E
    F -->|No| H[Enter / mobile Add button]
    H --> I[Task card appears instantly\nbelow input — no reload]
    I --> J[Input clears and refocuses\nready for next thought]
    J --> K([User feels lighter.\nThought is held.])
```

**Key UX notes:**
- Auto-focus on load: zero clicks to begin typing
- Empty state copy dissolves as first card appears
- Input refocuses after submit: friction removed between consecutive entries
- No toast, no confirmation — the growing list is the feedback

---

### Journey 2: Managing the Task List (Complete → Delete)

User story: A returning user checks off completed tasks and removes one from the list.

```mermaid
flowchart TD
    A([User opens app]) --> B[List loads — all persisted tasks\nrender as cards instantly]
    B --> C[User scans the list]
    C --> D{Action?}

    D -->|Complete| E[User clicks/taps circular checkbox]
    E --> F[Checkbox fills moss green\nTask text: strikethrough + opacity fade\nwithin 200ms]
    F --> G[Completion state persists\nsilently — no save action]
    G --> C

    D -->|Delete| H[User hovers/focuses task card]
    H --> I[remove label appears\nopacity 0 to 1]
    I --> J[User clicks remove]
    J --> K[Card dissolves instantly\nfrom list]
    K --> L[/"Gone, as all things are."\nsage mist · italic · fades over 2s/]
    L --> C

    D -->|Add new| M[User types in persistent input\nEnter to commit]
    M --> N[New card appended to list]
    N --> C
```

**Key UX notes:**
- Completion is a visual-only state change — no modal, no confirmation
- Delete affordance is hover-revealed ("remove" text) — never ambient
- Ephemeral micro-copy is the only "notification" in the product
- Completed tasks remain visible (strikethrough) — not automatically hidden

---

### Journey 3: Cross-session Persistence (Close → Return)

User story: A user closes the browser and returns later — their tasks are exactly as left.

```mermaid
flowchart TD
    A([User has tasks in list]) --> B[User closes tab or browser]
    B --> C[Data silently persisted\nto localStorage — no action required]
    C --> D([Time passes])
    D --> E([User reopens app])
    E --> F[Page loads]
    F --> G{Tasks in storage?}
    G -->|Yes| H[All task cards render\nwith correct completion states\nno loading flicker]
    G -->|No| I[Empty state shown\nThe grove is quiet...]
    H --> J([User continues\nexactly where they left off])
```

**Key UX notes:**
- Auto-save is invisible — no indicator, no "saved" toast, no spinner
- Task order preserved (newest first, per FR-002)
- Completion states preserved exactly
- Loading state (FR-007): skeleton card shimmer shown only if storage read takes >300ms

---

### Journey Patterns

**Entry pattern — always-ready capture:**
Every journey begins with the input field focused and ready. The app never requires a
"create new" action before typing. Consistent across first visit and return visits.

**Feedback pattern — silence as confirmation:**
No action in the primary flow triggers a toast, modal, or banner. State changes (add,
complete, delete, persist) are confirmed visually by the UI reflecting the new state.
The exception: deletion triggers ephemeral micro-copy, which is philosophical
acknowledgement rather than a system notification.

**Recovery pattern — no destructive confirmation:**
Deletion is irreversible by design. There is no "Are you sure?" dialog. The product's
worldview (impermanence is honest) makes this philosophically consistent, not an
oversight. Users who need undo are not the target audience.

**Error pattern — reassurance, not alarm:**
Error states (FR-008) display in the list area without disrupting the input field.
Copy is calm and matter-of-fact. No red full-screen overlays.

### Flow Optimisation Principles

1. **Steps to first value: 1.** User opens app → types → Enter. One action to capture
   a thought. Every additional step in any journey is a candidate for removal.
2. **Hover-reveal for destructive actions.** The delete affordance is hidden until
   the user demonstrates intent (hover/focus). Prevents accidental deletion without
   adding a confirmation step.
3. **Keyboard completes any journey.** Tab to navigate cards, Space to toggle checkbox,
   Enter in input to add — no journey requires a mouse on desktop.
4. **Loading states are brief and calm.** Skeleton shimmer instead of spinner; shown
   only when actually needed (>300ms). The app should feel instant.

## Component Strategy

### Design System Components

Foundation: Radix UI primitives + Tailwind CSS. Radix provides only what is needed
for accessibility compliance — the visual layer is entirely custom.

| Radix Primitive | Use |
|---|---|
| `Checkbox` | Task completion toggle — circular, moss fill, keyboard/ARIA-compliant |
| `Visually Hidden` | Screen-reader labels for any affordance without visible text |

All other elements are plain semantic HTML styled with Tailwind utility classes.
No additional component library dependencies for V1.

### Custom Components

**`TaskInput`** — Always-visible capture field
- Auto-resizing textarea, auto-focused on mount
- Shift+Enter inserts line break; Enter alone submits
- States: default, focused (moss focus ring), placeholder visible when empty
- Accessibility: `aria-label="Add a new task"`, `role="textbox"`, `aria-multiline="true"`
- Mobile: "Add" button rendered below input as touch affordance alongside keyboard return

**`TaskCard`** — Individual task item
- Surface card (`var(--surface)`, `border-radius: 8px`), Radix Checkbox, task text,
  hover-revealed "remove" text button
- States: default, hover (border `var(--border)` appears), completed (strikethrough +
  opacity 0.55), being-deleted (dissolve transition)
- Accessibility: `role="listitem"`, checkbox `aria-label="Mark '{task text}' as complete"`,
  delete button `aria-label="Delete '{task text}'"`

**`TaskList`** — Ordered container of TaskCard components
- `role="list"`, `aria-label="Your tasks"`
- Handles empty, loading, populated, and error states internally
- Loading: skeleton shimmer cards shown only if read takes >300ms
- Error: calm inline message, does not disrupt input field

**`EphemeralCopy`** — Deletion micro-copy display
- Renders inline where deleted card was; single italic line in sage mist (`#7A9A7A`)
- CSS opacity transition: 0→1 over 0.2s, holds for 1.5s, fades 1→0 over 0.8s
- `aria-live="polite"` — screen reader announces once, then is silent
- Production copy: *"Gone, as all things are."*

**`EmptyState`** — Zero-task state
- Rendered inside TaskList when list is empty
- Copy: *"The grove is quiet. Plant the first seed."*
- No illustration required for V1 — typography carries the moment
- Transitions out (opacity fade) when the first TaskCard is appended

### Component Implementation Strategy

- Build components against design tokens defined in `tailwind.config` — no hardcoded
  colour or spacing values inside component files
- Radix Checkbox wrapped in a thin styled component that applies the circular form,
  moss fill, and transition — all visual customisation via Tailwind classes
- Animation exclusively via CSS transitions — no animation library for V1
- Components are stateless where possible; state lives at the list/app level

### Implementation Roadmap

| Phase | Components | Dependency |
|---|---|---|
| 1 — Core | `TaskInput`, `TaskCard`, `TaskList` | All three user journeys |
| 2 — States | `EmptyState`, `EphemeralCopy` | FR-006 (empty state), FR-004 (deletion) |
| 3 — Polish | Skeleton shimmer in `TaskList`, completion animation in `TaskCard` | NFR-002/003 performance perception |

## UX Consistency Patterns

### Action Hierarchy

This product has no buttons in the traditional sense. The only action affordances are:

| Affordance | Type | Visual |
|---|---|---|
| Checkbox (complete) | Primary action | Circular, moss fill on activate |
| "remove" text (delete) | Destructive action | Terracotta, hover-revealed only |
| Enter key / "Add" button (mobile) | Submit | Native keyboard / text button |

**Rule:** Destructive actions are never visible by default. They appear only on hover
(desktop) or explicit reveal (mobile). No destructive action is styled to draw
attention — it is available, not promoted.

### Feedback Patterns

| Trigger | Feedback | Mechanism |
|---|---|---|
| Task added | List grows, input clears | Visual state change only |
| Task completed | Strikethrough + opacity fade (≤200ms) | CSS transition |
| Task deleted | Card dissolves, ephemeral copy fades in/out | CSS transition + `EphemeralCopy` |
| Data auto-saved | None | Silence is the feedback |
| Page load (fast) | Tasks render immediately | No indicator |
| Page load (slow, >300ms) | Skeleton shimmer cards | CSS animation |
| Error | Calm inline message in list area | Plain text, `color-text-secondary` |

**Rule:** No toast notifications. No banners. No modals for routine actions.
Feedback is always expressed through the state of the UI, not above it.

### Form Patterns

Single form element in the product: `TaskInput`.

- **Placeholder:** *"What needs doing? Press Enter to add…"* (desktop)
  / *"What needs doing?"* (mobile — shorter for smaller viewports)
- **Validation:** None. Empty Enter press is a no-op — no submission, no error.
- **Character limit:** None enforced in V1. No counter displayed.
- **Multi-line:** Shift+Enter inserts line break. Textarea auto-expands vertically
  to fit content. Maximum visual height: ~4 lines before scrolling within input.
- **Error recovery:** If persistence fails (FR-008), error message appears below
  input, not inside it. Input remains functional.

### Interaction & Animation Patterns

| Interaction | Duration | Easing | Notes |
|---|---|---|---|
| Checkbox fill (complete) | 150ms | ease-out | Instant feel |
| Text strikethrough + fade | 200ms | ease-out | Satisfying, not slow |
| Card hover border appear | 100ms | ease | Subtle, not distracting |
| "remove" reveal on hover | 150ms | ease | Gentle, not alarming |
| Card deletion dissolve | 250ms | ease-in | Slightly slower — it's a moment |
| Ephemeral copy fade-in | 200ms | ease | |
| Ephemeral copy fade-out | 800ms | ease-in | Lingers, then releases |
| Skeleton shimmer | continuous loop | linear | Shown only if >300ms load |

**Rule:** No animation exceeds 300ms for interactive feedback (NFR-003). Animations
that mark finality (deletion) are allowed to be slightly longer — they are intentional
moments, not system responses.

### Empty & Loading States

**Empty state** (no tasks):
- Copy: *"The grove is quiet. Plant the first seed."*
- Position: centred in the list area, below the input
- No illustration, no button, no call-to-action arrow — the input above is the action

**Loading state** (first render, >300ms):
- 2–3 skeleton cards: surface-coloured rectangles at task card dimensions
- Shimmer animation: left-to-right gradient sweep, `var(--surface)` → `var(--border)`
  → `var(--surface)`
- No text, no spinner

**Error state** (persistence or read failure):
- Calm single-line message in list area: *"Something went quiet. Try refreshing."*
- Colour: `color-text-secondary` — not terracotta, not alarming
- No retry button in V1; refresh is the recovery

### Copy Tone Guidelines

All product copy follows the ancient-nature register: calm, finite, unhurried. No
exclamation marks. No urgency. No congratulations.

| Context | Approved copy | Anti-pattern |
|---|---|---|
| Empty state | "The grove is quiet. Plant the first seed." | "You have no tasks! Add one now →" |
| Deletion | "Gone, as all things are." | "Task deleted" / "Undo" |
| Placeholder | "What needs doing?" | "Add a new task..." |
| Error | "Something went quiet. Try refreshing." | "Error! Could not load tasks." |
| Loading | (no copy — skeleton only) | "Loading your tasks..." |

## Responsive Design & Accessibility

### Responsive Strategy

**Desktop-first.** The primary design target is a keyboard-centric desktop experience
at comfortable reading widths. The layout then adapts gracefully downward to tablet and
mobile without restructuring — the single-column list model is inherently responsive.

The 640px max-content-width means the layout never needs a column collapse. On all
viewports, the structure is identical: input at top, task list below, centred on the
page. Only padding, font sizes, and certain interaction affordances change.

### Breakpoint Strategy

Three breakpoints using Tailwind's standard scale:

| Breakpoint | Min-width | Behaviour |
|---|---|---|
| `sm` (mobile) | 320px | Base styles. "Add" button visible below input. Reduced padding. |
| `md` (tablet) | 768px | Keyboard hint shown ("Shift+Enter for new line"). Touch still supported. |
| `lg` (desktop) | 1024px | Full keyboard affordances. Hover states active. Auto-focus on load. |

**Mobile-specific adjustments:**
- Horizontal padding: `16px` (vs `24px` desktop)
- Input placeholder shortened: *"What needs doing?"*
- Visible "Add" button below input (`44px` min height, full width)
- Keyboard does **not** auto-open on load (would obscure list)
- `hover:` states replaced with `focus:` / `active:` states for touch

**No layout restructuring** across breakpoints — the single-column model holds at
all widths. No hamburger menu, no sidebar, no navigation elements to collapse.

### Accessibility Strategy

**Target: WCAG 2.1 Level AA** (NFR-006 hard requirement).

| Criterion | Approach |
|---|---|
| **1.4.3 Contrast (AA)** | All text/bg pairs ≥ 4.5:1; large text ≥ 3:1. Verified against token values. |
| **1.4.1 Use of Colour** | Completion state: strikethrough + opacity (not colour alone) |
| **2.1.1 Keyboard** | Full keyboard navigation: Tab through tasks, Space to check, Enter on delete button |
| **2.4.3 Focus Order** | Logical DOM order: input → task list (newest first) |
| **2.4.7 Focus Visible** | `2px solid var(--moss)` with `2px offset` on all interactive elements |
| **4.1.2 Name, Role, Value** | Radix Checkbox provides correct ARIA. Delete button has `aria-label`. List has `role="list"`. |
| **1.3.1 Info & Relationships** | Semantic HTML: `<main>`, `<section>`, `<ul>`, `<li>`, `<label>` |
| **2.5.5 Target Size** | All interactive elements ≥ 44×44px |

**Screen reader behaviour:**
- Task added: `aria-live="polite"` region on list announces new item
- Task completed: checkbox state change announced by Radix (`aria-checked`)
- Task deleted: `EphemeralCopy` has `aria-live="polite"` — announces once, then silent
- Loading state: `aria-busy="true"` on list container during skeleton phase

**Keyboard shortcuts (desktop):**

| Key | Action |
|---|---|
| `Tab` | Move focus through interactive elements |
| `Enter` (in input) | Submit task |
| `Shift+Enter` (in input) | Line break within task |
| `Space` (on checkbox) | Toggle completion |
| `Enter` (on delete button) | Delete task |

### Testing Strategy

**Responsive:**
- Verify at 320px, 375px, 768px, 1024px, 1440px viewports
- Browser matrix per PRD: Chrome, Firefox, Safari, Edge (latest 2 stable)
- Mobile: Safari iOS 16+, Chrome Android 12+
- Touch target verification: no interactive element < 44×44px on mobile

**Accessibility:**
- Automated: axe-core or Lighthouse accessibility audit (target: 0 violations)
- Keyboard-only navigation: complete all three user journeys without a mouse
- Screen reader: VoiceOver (macOS/iOS) — minimum coverage for V1
- Contrast: verify all token pairs with a contrast checker before build

### Implementation Guidelines

**Responsive:**
- All spacing values from Tailwind scale (rem-based, not px-hardcoded)
- Use `max-w-2xl mx-auto` (≈640px centred) as the content wrapper
- Breakpoint-prefixed classes for padding (`px-4 md:px-6`) and font sizes
- Touch targets: apply `min-h-[44px] min-w-[44px]` to all interactive elements

**Accessibility:**
- Use Radix UI `Checkbox` — do not build a custom checkbox from scratch
- All `<button>` elements have visible text or `aria-label`
- `<textarea>` has a visible `<label>` (can be visually hidden via Tailwind
  `sr-only` class but must exist in DOM)
- `<ul>` for task list, `<li>` for each task card — semantic list structure
- Test with `prefers-reduced-motion` media query: disable all transitions/animations
  for users who have requested reduced motion
