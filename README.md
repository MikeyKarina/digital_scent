# Digital Scent — Project Command Centre

A responsive, glassmorphism-style project dashboard for planning and tracking Digital Scent Prototype 01.

## Run it
1. Extract the ZIP file.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari).
3. No build tools or server are required. Internet access is only used for optional Google Fonts; the interface and charts are implemented locally.

## Features
- Project overview with completion and readiness metrics.
- Six-stage roadmap with interactive task checklists.
- Requirements readiness donut chart.
- Editable KES component cost estimates and bar chart.
- System architecture and sample DSC v0.1 packet.
- Interactive scent-signal simulator (software-only; does not control hardware).
- Project journal and update modal.
- Local browser persistence using localStorage.
- Export project state to JSON.
- Light/dark appearance toggle.
- Responsive layout for desktop, tablet and mobile.

## Important notes
- All progress, requirement status, notes and cost edits are saved in this browser on this device.
- The initial costs are illustrative planning allowances, not verified current supplier quotations.
- The simulator is a visual demonstration only. It does not connect to an ESP32 or emit scents.
- The proposed DSC format is a project concept, not an established industry standard.
- Before connecting physical hardware, verify exact board pinouts, MOSFET driver logic compatibility, fan current ratings, power supply capacity and wiring against the component datasheets.
- Fragrance materials require appropriate safety documentation, ventilation and exposure controls.

## Files
- `index.html` — page structure
- `styles.css` — visual design, responsive layout and animations
- `app.js` — dashboard logic, charts, persistence and simulator

## ChatGPT project handoff (manual two-way sync)
This static website cannot directly read or write a ChatGPT conversation. Use the built-in handoff instead:
1. Click **Export for ChatGPT** in the sidebar. This downloads `digital-scent-chatgpt-handoff.json` with the latest local progress, checklist, budget and journal.
2. Attach that JSON file to this Digital Scent chat and ask for a progress review or a specific update.
3. If ChatGPT returns an updated Digital Scent JSON file, save it to your computer.
4. Click **Import ChatGPT update** in the dashboard and select that file. Confirm to replace the browser's current project state.

Keep a copy of each export as a backup. Import replaces the current saved state in that browser. This is a deliberate manual sync: no credentials, private chat access, server, or external API key is required.
