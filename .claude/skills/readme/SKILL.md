---
name: readme
description: Use when creating a README or editing its header, title, logo or badges in one of Rareș's projects.
---

# READMEs

For projects with a README, use this header format — centered logo, centered `<h1>` title, centered row of badges underneath:

```html
<div align="center"><img src="logo.svg" alt="" width="64" height="64"></div>
<h1 align="center">Project Name</h1>
<div align="center">
  <img alt="..." src="https://img.shields.io/...">
</div>
```

Only include badges that are genuinely true for the project right now (an existing CI pipeline, actual coverage reporting, a real licence file) — don't add placeholder or aspirational badges for services that aren't actually wired up. If there's nothing genuine to badge yet, omit the badges block rather than filling it with dead links.
