# CellHaus Accelerator

Static site for the CellHaus Accelerator, Cohort 2 (Kobe and San Francisco, 2027). CellHaus is a Haus program. It helps patient-founders and early-stage cell and gene therapy companies find a path to N-of-1 treatment in Kobe, then grow into trials.

Draft: https://cellhaus-draft.netlify.app

Part of the [Biopunk ecosystem](https://biopunk.community).

Search engines are asked not to index this draft. Do not deploy to production until launch.

## Local preview

From this folder:

```bash
npm run dev
```

That starts the Netlify CLI, serves `site/`, and emulates Netlify Forms. Open the local URL the CLI prints.

## Deploy

```bash
npm run deploy:draft   # draft URL, not production
npm run deploy:prod    # production, only at launch
```

After the first deploy, turn on form detection in Netlify (Site configuration, Forms) and redeploy so applications arrive. Send notifications for the `apply` form to elliot@haus.fund.

## Layout

Published files live in `site/`. `design/` holds the original design canvases and is not deployed. Brand, copy rules, and program facts are in `CLAUDE.md`.
