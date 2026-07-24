# Promptsmith

**A meta-prompt workbench.** Pick a department and a use case, fill in a short structured
brief, and Promptsmith assembles a polished, ready-to-paste AI prompt using a proven
seven-part framework. It also produces a human briefing document and a coding-agent
hand-off from the same inputs.

> Department + use case → dynamic form (with branching logic) → meta-prompt engine →
> a ready-to-paste prompt, an SOP / briefing, or a coding-agent hand-off. Regenerate,
> refine, save as a template, and share with your team.

## Features

- **8 departments, 32 use cases** — Engineering, Marketing & Growth, Sales,
  Product & Design, Customer Support, Data & Analytics, People & HR, and
  Operations & Strategy, each with tailored use cases.
- **Dynamic forms with branching** — each use case renders its own questions;
  answers reveal follow-up fields (e.g. turning on *Include unit tests* reveals a
  *Test framework* field).
- **The seven-part framework** — every prompt is assembled from
  **Role · Context · Task · Format · Constraints · Examples · Reasoning**, shown live
  as you type via an anatomy legend.
- **Three outputs from one brief**
  - **AI prompt** — a structured, ready-to-paste meta-prompt.
  - **SOP / briefing** — a human-readable document to hand to a teammate.
  - **Coding hand-off** — a task spec formatted for a coding agent
    (engineering & data use cases).
- **Regenerate & refine** — adjust verbosity (Concise / Balanced / Detailed) and
  rigour (Guidance / Strict), or add free-text instructions to weave in.
- **Templates** — save a filled-in brief to your browser and reload it later.
- **Share links** — copy a link that encodes the whole brief in the URL, so a
  teammate opens it pre-filled.
- **Light & dark themes**, keyboard-accessible, and fully responsive.

## Running it

Promptsmith is a single, self-contained HTML file with **no build step, no backend,
and no dependencies**. Everything runs in the browser; templates use `localStorage`.

- **Open directly** — double-click `index.html`, or open it in any modern browser.
- **Serve locally** —

  ```bash
  python3 -m http.server 8000
  # then open http://localhost:8000
  ```

- **Host on GitHub Pages** — in the repository settings, enable Pages from the
  `main` branch (root). The app will be served at your Pages URL and share links
  will work.

## Project structure

```
promptos/
├── index.html   # the entire application (markup, styles, and logic)
└── README.md
```

## How the engine works

Each field is tagged with the framework slot it feeds (context, task, constraint,
format, or example). When you fill the form, the engine buckets your answers into
those slots, phrases them as clear instructions, and renders three views of the same
underlying model. Because the mapping is data-driven, adding a new use case is just a
matter of describing its fields and role — no new rendering code required.

## Tech

Vanilla HTML, CSS, and JavaScript. No framework, no bundler, no network calls.
