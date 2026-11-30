# STEMbotix LMS: Manager role mockup

A clickable, single-file prototype explaining the new **Manager** role
(Super Admin → Manager → Departments → Institutes → Instructors & Students).
Sample data only, with no backend.

## Open it
Double-click `manager-mockup/index.html`, or open it in any modern browser. There's no build step.
It needs internet access only for the two CDN scripts (Tailwind and Chart.js 4.4.1).

## Demo tips
- Click **▶ Start walkthrough** (bottom-right) for the 14-step guided tour. It resets the sample data first.
  Arrow keys step through it, and Esc closes it.
- Use the **Viewing as** dropdown to switch between Super Admin, Riya Sharma and Vikram Rao.
- **↺ Reset demo data** in the sidebar undoes any edits.

## Editing the numbers
All sample data is in the `const DATA = {...}` object at the top of the `<script>`.
Department and portfolio totals are calculated from it. For example, shared instructors
such as Arjun Mehta are counted once.
