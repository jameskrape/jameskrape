<!--
  Profile README for github.com/jameskrape. Hand-curated on purpose.

  Projects are grouped by theme, one "##" heading per group. To feature a
  project: copy one of the blocks into the group it belongs to. The most
  substantial projects get a full-width block that opens with a one-line
  hook in bold; smaller ones sit in a two-column grid, so keep each table at
  an even number of cells. Images live in assets/ (JPEG, ~1200px wide, and
  the same height across a grid row so it lines up). Add the project to the "Jump to" row
  under the intro as well. Jump links must use #user-content-<anchor>, because
  a plain #anchor does not scroll on the profile page. The anchor is the
  heading text, lowercased, with spaces turned into hyphens.

  Two regions are generated and must not be hand-edited: anything between
  BEGIN:repos / END:repos and BEGIN:writing / END:writing is overwritten by
  scripts/update-readme.mjs on every workflow run. Each region carries its
  own heading and is left empty when it has nothing to show, so the page
  never ends on a placeholder. A repo linked anywhere above the repos marker
  counts as featured and is dropped from the generated list, so promoting
  something is just a matter of writing a block for it. To keep a repo off
  the page entirely, add its name to .github/readme-ignore.txt.

  The banner is generated too: assets/src/banner.html is the layout, rendered
  through headless Chromium with a palette copied from jameskrape.com. See
  assets/src/render-banner.mjs.
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" width="100%" alt="James Krape. Builder. Leader. Writer.">
</picture>

Data and analytics by day. The rest of the time I build data tools, AI experiments, things for the woodshop, and the occasional simulation that exists only because I wanted to know the answer.

The résumé lives on **[LinkedIn](https://www.linkedin.com/in/jameskrape)**.

**Jump to:** [Casebook](#user-content-casebook) · [Workshop Planner](#user-content-workshop-planner) · [Lumber Cut Planner](#user-content-lumber-cut-planner) · [Tierboard](#user-content-tierboard) · [ez-md](#user-content-ez-md) · [FlightOps Intelligence](#user-content-flightops-intelligence) · [Workshop Injury Intelligence](#user-content-workshop-injury-intelligence) · [Hearth](#user-content-hearth) · [My homelab](#user-content-my-homelab) · [Blink Light](#user-content-blink-light) · [Fly Golf](#user-content-fly-golf) · [AnalystOS](#user-content-analystos) · [AgentTape](#user-content-agenttape)

## Tools

### [Casebook](https://github.com/jameskrape/casebook)

<a href="https://github.com/jameskrape/casebook"><img src="assets/casebook.jpg" width="100%" alt="Casebook title card: the line 'Your AI gives you possible causes. You check which are true.' beside a made-up question about why calls went up 30% in October, with its answer, '2 of 9 sources checked by you', and three findings labelled You checked this, Sources disagree and Ruled out"></a>

**Your AI gives you possible causes. You check which are true.**

Casebook keeps each finding next to the report, email or person it came from. You check the sources, and the answer you share shows which ones you checked. It's free and runs on your own computer.

**[Download](https://github.com/jameskrape/casebook/releases)**&emsp;[Source](https://github.com/jameskrape/casebook)&emsp;<sub>`Go` `MCP` `AI agents` `desktop app`</sub>

<table>
<tr>
<td width="50%" valign="top">

<a href="https://jameskrape.github.io/workshop-planner/"><img src="assets/workshop-planner.jpg" width="100%" alt="Workshop Planner title card: the line 'Know the layout works before you move the 300 lb cabinet' beside a floor plan of a garage with a sedan, table saw and workbench, and a warning that the workbench blocks 2 feet of the table saw's outfeed clearance"></a>

### [Workshop Planner](https://github.com/jameskrape/workshop-planner)

Find out the bench blocks the table saw before you move it. Draw your garage to the sixteenth of an inch, place the tools and the car, and see every clearance the layout breaks. When a layout holds up, it gives you the order to move things in.

**[Live demo](https://jameskrape.github.io/workshop-planner/)**&emsp;[Source](https://github.com/jameskrape/workshop-planner)&emsp;<sub>`woodworking` `2D and 3D` `TypeScript`</sub>

</td>
<td width="50%" valign="top">

<a href="https://jameskrape.github.io/lumber-cut-planner/"><img src="assets/lumber-cut-planner.jpg" width="100%" alt="Lumber Cut Planner: a sheet of birch plywood laid out as a cut plan, with red dots marking the cuts"></a>

### [Lumber Cut Planner](https://github.com/jameskrape/lumber-cut-planner)

Tell it the plywood and boards you have and the parts you need. It lays out cuts a table saw can actually make, edge to edge with the blade kerf taken out, numbers them in the order you'll make them, and points out the offcuts worth keeping. It keeps working offline once loaded.

**[Live demo](https://jameskrape.github.io/lumber-cut-planner/)**&emsp;[Source](https://github.com/jameskrape/lumber-cut-planner)&emsp;<sub>`woodworking` `cut optimization` `offline web app`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://jameskrape.github.io/tierboard/"><img src="assets/tierboard.jpg" width="100%" alt="Tierboard: a pizza tier list with S, A, B and F tiers, one card mid-drag"></a>

### [Tierboard](https://github.com/jameskrape/tierboard)

Someone at lunch says "let's rank every pizza place in town." Paste a list, drag it into tiers, share a link: fast enough to finish before the conversation moves on. Voting, presentation mode and PNG export stay a keystroke away. No login, no backend.

**[Live demo](https://jameskrape.github.io/tierboard/)**&emsp;[Source](https://github.com/jameskrape/tierboard)&emsp;<sub>`TypeScript` `no backend`</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/jameskrape/ez-md"><img src="assets/ez-md.jpg" width="100%" alt="ez-md title card: the line 'Type on the finished page' beside the editor window, where a launch checklist's table is being edited one cell at a time"></a>

### [ez-md](https://github.com/jameskrape/ez-md)

A small Markdown editor for Windows that lets you type on the finished page. Tables edit cell by cell, and one line of JSON switches the whole layout. Native Rust, one exe of about 9 MB. It's the one I use.

**[Download](https://github.com/jameskrape/ez-md/releases/latest)**&emsp;[Source](https://github.com/jameskrape/ez-md)&emsp;<sub>`Rust` `Markdown` `Windows`</sub>

</td>
</tr>
</table>

## Dashboards

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/jameskrape/airline-ops"><img src="assets/airline-ops.jpg" width="100%" alt="FlightOps Intelligence Executive Overview for August 2026: six KPI tiles including 73.3% on-time arrival, above the start of a network health trend and an operations brief"></a>

### [FlightOps Intelligence](https://github.com/jameskrape/airline-ops)

Three years of U.S. airline delays, from the whole network down to a single route. 36 months of DOT on-time reporting (23.0 million flights) you can actually interrogate, by route, carrier or delay cause.

**[Live demo](https://airline-ops.streamlit.app/)**&emsp;[Source](https://github.com/jameskrape/airline-ops)&emsp;<sub>`Streamlit` `DuckDB` `analytics` `Python`</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/jameskrape/shop-injury-intelligence"><img src="assets/shop-injury-intelligence.jpg" width="100%" alt="Workshop Injury Intelligence title card: 'What sends workshop users to the ER?' beside ranked bars of estimated U.S. ER-treated injuries, adults, annual average 2006 to 2025: bench or table saw 33,000, grinder 19,700, saw unspecified 14,300, circular saw 11,300, drill 10,300. A label reads no exposure denominator."></a>

### [Workshop Injury Intelligence](https://github.com/jameskrape/shop-injury-intelligence)

What actually sends people from the workshop to the ER. Twenty years of U.S. emergency-department data, by tool, body region and how it happened. These are estimated injury counts, not the odds of getting hurt.

**[Live demo](https://shop-injury-intelligence.streamlit.app/)**&emsp;[Source](https://github.com/jameskrape/shop-injury-intelligence)&emsp;<sub>`survey statistics` `Streamlit` `DuckDB` `Python`</sub>

</td>
</tr>
</table>

## My setup

### [Hearth](https://github.com/jameskrape/hearth)

<a href="https://github.com/jameskrape/hearth"><img src="assets/hearth.jpg" width="100%" alt="Hearth title card: the line 'A quiet, colorful home screen for Fire TV and Android TV, built for the remote' beside a TV home screen with a clock over a dusk landscape, above a row of app tiles labelled Demo"></a>

**The home screen on my own TV.**

A quiet, colorful launcher for Fire TV and Android TV, with animated scenes and remote-first navigation. Your apps in your order, and no ads, recommendations, accounts or analytics.

**[Download](https://github.com/jameskrape/hearth/releases/latest)**&emsp;[Source](https://github.com/jameskrape/hearth)&emsp;<sub>`Kotlin` `Android TV` `Fire TV`</sub>

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/jameskrape/homelab-public"><img src="assets/homelab.jpg" width="100%" alt="My Homelab: one retired desktop running apps, games and experiments"></a>

### [My homelab](https://github.com/jameskrape/homelab-public)

A retired desktop running Proxmox: everyday apps, game servers for friends, and a sandbox for experiments. Written as a guide for someone who has never run a server, backups and restores included.

**[Source](https://github.com/jameskrape/homelab-public)**&emsp;<sub>`Proxmox` `self-hosting` `guide`</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/jameskrape/blink-light"><img src="assets/blink-light.jpg" width="100%" alt="Blink Light: a blink(1) USB light glowing from a laptop port"></a>

### [Blink Light](https://github.com/jameskrape/blink-light)

A USB light that knows what my day is doing. It glows red while I'm in a meeting, flashes gold two minutes before standup, breathes blue when an AI coding agent finishes, and thumps orange-red when a GitHub Actions run I started fails.

**[Source](https://github.com/jameskrape/blink-light)**&emsp;<sub>`Python` `hardware` `AI agents`</sub>

</td>
</tr>
</table>

## Experiments

### [Fly Golf](https://github.com/jameskrape/fly-golf)

<a href="https://jameskrape.github.io/fly-golf/"><img src="assets/fly-golf.webp" width="100%" alt="Fly Golf gameplay: a cartoon fly with a golf bag swings on a low-poly tee, and the camera follows the ball over a pond to a striped green with a yellow flag."></a>

**What happens when you hand a fruit fly's brain a golf bag.**

Fly Golf takes the reconstructed wiring of a real male fruit fly's brain and nerve cord (166,700 neurons, 25.6 million connections), simulates it spike by spike, and puts it on a 3D golf course. Club, aim and power are read out of its neural activity. It has broken 100 in 13 of 46 rounds, with a best of 88.

**[Recorded demo](https://jameskrape.github.io/fly-golf/)**&emsp;[Source](https://github.com/jameskrape/fly-golf)&emsp;<sub>`connectome` `spiking neural sim` `Three.js` `Python`</sub>

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/jameskrape/analystos"><img src="assets/analystos.jpg" width="100%" alt="AnalystOS with generated demo data: the question 'We made our sales number last quarter, but we missed our target for net profit. What happened?' above a waterfall from a $3.79M operating profit plan to $1.93M actual. Only the larger bars carry a driver label. A line below reads residual $0.00."></a>

### [AnalystOS](https://github.com/jameskrape/analystos)

Ask why a number moved, and get an answer where every figure links back to its SQL. It started as a test of how big a system I could get out of Claude. The company in the demo is made up.

**[Source](https://github.com/jameskrape/analystos)**&emsp;<sub>`analytics` `semantic layer` `SQL` `Python` `TypeScript`</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/jameskrape/agent-tape"><img src="assets/agent-tape.jpg" width="100%" alt="AgentTape title card: the app icon and wordmark over the lines 'The flight recorder for AI coding agents' and 'Every claim, file, and approval on the record', a REC indicator for one run, and a timeline of six recorded events from the prompt to passing checks"></a>

### [AgentTape](https://github.com/jameskrape/agent-tape)

Did your coding agent really read the lines it cites? AgentTape records the run and checks each citation against the recording. It's a version 0.1 take on something I think about a lot: how you check an agent's work.

**[Source](https://github.com/jameskrape/agent-tape)**&emsp;<sub>`Python` `AI agents` `MCP` `Claude Code`</sub>

</td>
</tr>
</table>

<!-- BEGIN:repos -->
## Elsewhere on GitHub

- **[lubbock-home-values-2023](https://github.com/jameskrape/lubbock-home-values-2023)**: Mapping and forecasting Lubbock home values to decide where to buy, using Zillow data.<br><sub>Python · updated 2026-12-26</sub>
- **[schedule-wrecker](https://github.com/jameskrape/schedule-wrecker)**: A Java Swing homework calendar, built in 2019 for a college project management class.<br><sub>Java · updated 2026-12-26</sub>
- **[flappy-bird-java](https://github.com/jameskrape/flappy-bird-java)**: A Flappy Bird clone in Java Swing, written in 2017 as a high school final project.<br><sub>Java · updated 2026-12-26</sub>
- **[email-signature](https://github.com/jameskrape/email-signature)**: Create email signatures with hosted images, contact links, live preview, and HTML export. No build step.<br><sub>JavaScript · updated 2026-12-16</sub>
- **[claude-code-speedometer](https://github.com/jameskrape/claude-code-speedometer)**: Claude Code plugin: your usage windows and context as a gauge cluster beside the chat<br><sub>TypeScript · updated 2026-12-16</sub>
<!-- END:repos -->

<!-- BEGIN:writing -->
<!-- END:writing -->
