# QueueLess — Digital Clinic Queue & Token Concept

[← Back to Showcase](../../README.md) · [Open Interactive Figma Prototype](https://www.figma.com/proto/TT9MK1XpYeWolgnBjxcCe4/QueueLess-%E2%80%93-Live-Clinic-Queue?node-id=3-226&starting-point-node-id=3%3A195&t=uuVSUEAAeVcFpYl6-1)

| Attribute | Details |
| :--- | :--- |
| **Project Type** | Conceptual digital clinic queue and token-booking interface |
| **Status** | Figma-only concept · Not a developed or live application |
| **Perspectives** | Patient-facing booking & live tracking · Clinic reception dashboard |
| **Screens** | Homepage · Book Token · Live Queue · Reception Dashboard |
| **Interactive Prototype** | [Launch QueueLess in Figma](https://www.figma.com/proto/TT9MK1XpYeWolgnBjxcCe4/QueueLess-%E2%80%93-Live-Clinic-Queue?node-id=3-226&starting-point-node-id=3%3A195&t=uuVSUEAAeVcFpYl6-1) |
| **Sampled Palette** | Slate Navy `#0F1F2E` · Primary Teal `#0F766E` · Soft Mint `#CCFBF1` · Cool Surface `#F6F8F9` · Alert Amber `#FEF3C7` |

> **Concept disclaimer:** QueueLess is a Figma-only UI concept created to explore clearer clinic queue experiences. It is **not** a developed, deployed, or live website. All displayed clinic counts, wait-time figures, revenue numbers, doctor profiles, fees, and patient names inside the mockups are **illustrative UI placeholders**, not user research or real-world metrics.

---

## Problem Being Addressed

Local clinics and outpatient waiting rooms often run on paper lists or opaque verbal call-outs. Patients sit in crowded waiting rooms without knowing how many people are ahead or when their turn might actually arrive — creating anxiety for patients and repetitive status inquiries for reception staff.

QueueLess explores how a calm, legible digital token interface can give **both sides** immediate visibility into queue movement.

---

## Patient Booking Journey

```text
Homepage  →  Step 1: Choose Doctor  →  Step 2: Pick Time Slot  →  Step 3: Confirm Token  →  Live Queue Tracking
```

---

## Screen Walkthrough

### 01 · Homepage

<p align="center">
  <a href="./assets/01-homepage.png">
    <img src="./assets/01-homepage.png" alt="QueueLess homepage concept displaying headline Skip the waiting room, not your turn, Book my token and Track a token buttons, Now Serving A-14 dark card, token A-19 preview, and smart alert callout" width="760" />
  </a>
</p>

- Opens with a clear, reassuring value proposition: *"Skip the waiting room, not your turn."*
- Offers two immediate paths: `Book my token` (primary teal fill) and `Track a token` (clean outlined button).
- Uses a high-contrast dark card on the right to preview the core product idea right away — showing `Now Serving A-14`, the patient's token `A-19` with remaining wait context, and a proposed amber `Smart alert` notifying the patient when to leave home.

---

### 02 · Book Token

<p align="center">
  <a href="./assets/02-book-token.png">
    <img src="./assets/02-book-token.png" alt="QueueLess Book Token screen showing three-step indicator, doctor selection cards with live wait counts, available time slot pills, and booking summary card" width="760" />
  </a>
</p>

- Structures booking into a linear three-step progression: `Step 1 Doctor → Step 2 Time slot → Step 3 Confirm`.
- Lists doctor cards with specialty and queue count (e.g., waiting patient count) so patients can pick with realistic context. The active choice (`Dr. Ananya Mehta`) is highlighted in soft mint (`#CCFBF1`) with a crisp teal checkmark.
- Time slots appear directly underneath as scannable pill buttons (`10:30` through `12:30`), while a right-hand `Booking summary` card consolidates doctor, slot, token ID (`A-19`), estimated wait, and fee before confirming.

---

### 03 · Live Queue (Patient Tracking)

<p align="center">
  <a href="./assets/03-live-queue.png">
    <img src="./assets/03-live-queue.png" alt="QueueLess Live Queue tracking screen with dark A-19 token card, estimated turn 11:42 AM, progress bar, shift token button, and chronological queue timeline" width="760" />
  </a>
</p>

- **Token tracking:** A dark navy anchor card keeps the user's assigned token (`A-19`) unmistakable at a glance, backed by a linear teal progress bar and remaining count (`5 patients ahead of you`).
- **Estimated wait presentation:** Displays a clear target timestamp (`Estimated turn: 11:42 AM`) rather than making patients do mental math.
- **Thoughtful flexibility:** Includes a proposed self-service action — `Running late? Shift by 2 tokens` — to help late patients step back gracefully instead of missing their consultation or stalling the line.
- **Queue visibility:** A chronological timeline lists tokens `A-14` through `A-19` with restrained tint-coded status tags (`In consultation`, `Arrived at clinic`, `On the way`, `Running late`, `You`).

---

### 04 · Reception Dashboard (Clinic Staff View)

<p align="center">
  <a href="./assets/04-reception-dashboard.png">
    <img src="./assets/04-reception-dashboard.png" alt="QueueLess Reception dashboard concept showing four daily overview cards, Today's queue table with status indicators, Now serving A-14 dark panel, and staff action buttons" width="760" />
  </a>
</p>

- Consolidates clinic queue operations into a single uncluttered screen without nested sidebars or modal clutter.
- **Top summary strip:** Four clean cards surface daily operational snapshot metrics (patients today, average wait, no-shows, and illustrative fee total).
- **Queue table:** Displays each token alongside patient name and status (`In consultation`, `Waiting`, `On the way`, `Late`, `Booked`) with subtle warm highlighting on late entries.
- **Rapid-action panel:** Mirrors the dark anchor visual from the patient side to show `Now serving A-14`, paired with three direct reception actions: `Call next patient`, `Add walk-in`, and `Send delay alert`.

---

## Patient vs. Staff Interface Differences

| Aspect | Patient View (`Book Token` & `Live Queue`) | Clinic Staff View (`Reception Dashboard`) |
| :--- | :--- | :--- |
| **Primary Goal** | Know *my* turn and reduce waiting uncertainty | Manage *every* active token and keep flow moving |
| **Information Scope** | Single personal token + anonymized status timeline | Full daily summary strip + named queue table |
| **Anchor Card Focus** | Patient's own token (`A-19`), wait time & shift option | Current serving token (`A-14`) & operational actions |
| **Primary Actions** | Book token, choose slot, shift back if running late | Call next patient, add walk-in, send delay alert |
| **Visual Tone** | Airy, calm, reassuring with generous card padding | Crisp, scannable density designed for quick desk triage |

---

## Visual Design Decisions

<p align="center">
  <img src="./assets/palette.svg" alt="QueueLess sampled color palette showing Slate Navy #0F1F2E, Primary Teal #0F766E, Soft Mint #CCFBF1, Cool Surface #F6F8F9, and Alert Amber #FEF3C7" width="820" />
</p>

- **Healthcare-appropriate calm palette:** A soft cool-neutral backdrop (`#F6F8F9`) and crisp white cards avoid sterile harshness, while deep teal (`#0F766E`) and soft mint (`#CCFBF1`) signal active progress and calm confirmation.
- **High-contrast anchor panels:** Using deep slate navy (`#0F1F2E`) strictly for the primary live token card (`Now Serving` / `Your Token`) creates instant focal hierarchy from across a desk or phone screen.
- **Restrained alert signaling:** Warm soft amber (`#FEF3C7`) is reserved only for time-sensitive nudges — the departure smart alert, running-late timeline row, and staff delay alert button.
- **Cross-view consistency:** Identical top navigation, rounded card geometry, and type weights bridge the patient experience and reception dashboard so both feel like one unified product family.

---

## Prototype Link

Explore the interactive concept screens directly in Figma:  
**[Open QueueLess Interactive Prototype →](https://www.figma.com/proto/TT9MK1XpYeWolgnBjxcCe4/QueueLess-%E2%80%93-Live-Clinic-Queue?node-id=3-226&starting-point-node-id=3%3A195&t=uuVSUEAAeVcFpYl6-1)**

---

[← Previous Project: Klayers Craft](../klayers-craft/README.md) · [Back to Showcase](../../README.md)
