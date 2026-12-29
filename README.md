# Ultralight Fortran Stack

**Prototype testbed using hosted GitHub Actions to assemble `xlsx`-driven outputs into a lightweight UI component view.**

Developed for **[ded-beat-boutique.com](https://ded-beat-boutique.com)** and staged via GitHub Pages at **[eckohaus.github.io/Ultralight-Fortran-stack/](https://eckohaus.github.io/Ultralight-Fortran-stack/)**.

---

## Overview & Key Takeaway

This repository demonstrates a lightweight, GitHub-contained workflow pairing an HTML5/Bootstrap frontend with automated GitHub Actions deployment. At this stage, the staged UI runs as a static client-side interface—no Fortran runtime executes directly on GitHub Pages.

> **Evaluation Note:** As a prototype, this build confirmed that static hosting and client-side workflows are well suited for lightweight UI assembly and previewing. However, it also highlighted a clear need for **server-side extensibility** to handle dynamic formula processing, structured data mapping, and larger `xlsx` workflows more effectively—leading to the dedicated backend/server-side architecture used in subsequent builds.

---

## File Structure

```text
Ultralight-Fortran-stack/
├── .github/workflows/
│   ├── deploy.yml              # Automated GitHub Pages deployment
│   └── fortran-mirror.yml      # Fortran mirror workflow
├── Fortran/
│   └── ultralight.f90          # Fortran source stub
├── backend/
│   ├── app.py                  # Flask backend server
│   ├── requirements.txt        # Python dependencies
│   └── ultralight.py           # Python bridge helper
├── data/
│   └── results.json            # Sample structured output
├── formulae/
│   └── denpasar_node.md        # Formula reference notes
├── frontend/
│   ├── CNAME                   # Custom domain mapping
│   └── index.html              # Bootstrap UI component view
├── nginx/
│   └── nginx.conf              # Server proxy config (inactive on Pages)
├── LICENSE
└── README.md
```

## GitHub Actions Deployment

The deployment workflow (`.github/workflows/deploy.yml`) automatically:
1. Checks out the repository on push to the default branch.
2. Publishes the `frontend/` contents to the `gh-pages` branch.
3. Maintains the static site at [eckohaus.github.io/Ultralight-Fortran-stack/](https://eckohaus.github.io/Ultralight-Fortran-stack/).

## Current Status
* **Live Staging URL:** [eckohaus.github.io/Ultralight-Fortran-stack/](https://eckohaus.github.io/Ultralight-Fortran-stack/)
* **Developer:** [ded-beat-boutique.com](https://ded-beat-boutique.com)
* **Runtime:** Static frontend only; GitHub Pages serves static assets and does not execute Fortran directly.

## Path Toward Server-Side Extensibility

The `Fortran/`, `backend/`, and `nginx/` directories are preserved here as reference scaffolding for moving beyond static hosting:
1. **Server-Side API:** Run compiled Fortran executables behind a lightweight backend (e.g., Flask or Nginx CGI/API proxy) to return dynamic JSON payloads.
2. **Precomputed Outputs:** Generate deterministic tables offline and serve them through `data/results.json`.
3. **Dedicated Calculation Host:** Offload heavier `xlsx` mapping and numerical runs to an isolated server environment rather than client-side JavaScript.

## License

This project is released under the terms in the [`LICENSE`](./LICENSE) file (Creative Commons). Commercial deployments or custom server-side integrations developed from this prototype should be confirmed separately with Eckohaus Ltd.
