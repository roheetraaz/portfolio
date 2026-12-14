# Rohit Raj — Portfolio Website

Minimalist Quarto portfolio configured for direct GitHub Pages deployment (`output-dir: docs`).

## Structure

- `_quarto.yml` — Site navigation, `cosmo`/`darkly` theme toggle, `code-fold: true`, `page-layout: full`, and `output-dir: docs`
- `styles.css` — Custom Navy (`#003366`) & neutral design system
- `index.qmd` — Home page (Hero, 4-card Impact Strip, Experience, Education, Certifications & Awards, Skills)
- `quant/` — Quantitative Finance listing (`index.qmd`) and project pages
- `analytics/` — Business Analytics listing (`index.qmd`) and case study stubs
- `product/` — Product Analytics listing (`index.qmd`) and case study stubs
- `assets/Rohit_Raj_Resume.pdf` — Downloadable resume PDF
- `docs/` — Rendered static website ready for GitHub Pages

## Adding a New `.qmd` Case Study or `.ipynb` Notebook

1. Drop your new `.qmd` or `.ipynb` file into `quant/`, `analytics/`, or `product/`.
2. Include YAML frontmatter (in a `.qmd` file, or inside the first **Raw** cell of a `.ipynb` notebook) so it appears automatically in that section's listing:

   ```yaml
   ---
   title: "Your Project Title"
   date: "2026-12-01"
   date-format: "MMM YYYY"
   description: "One-line summary shown on the listing card."
   categories: [Python, Topic Tag]
   ---
   ```

   > **Tip for `.ipynb` notebooks:** Keep outputs saved in the notebook (default) or configure `execute: freeze: auto` in `_quarto.yml` if you want Quarto to execute notebooks only when modified.

3. Re-render the full site into `docs/`:

   ```powershell
   quarto render
   ```

4. Preview locally before pushing:

   ```powershell
   quarto preview
   ```

## Deploying to GitHub Pages

1. Initialize Git (if not already initialized), commit all files including `docs/`, and push to your GitHub repository (e.g., `roheetraaz/roheetraaz.github.io` or `roheetraaz/portfolio`):

   ```powershell
   git init
   git add .
   git commit -m "Build v1 Quarto portfolio"
   git branch -M main
   git remote add origin https://github.com/roheetraaz/<your-repo>.git
   git push -u origin main
   ```

2. On GitHub, open **Settings → Pages → Build and deployment**:
   - **Source**: Deploy from a branch
   - **Branch**: `main` and folder `/docs`
   - Click **Save**. Your site will publish at `https://roheetraaz.github.io/<your-repo>/` (or `https://roheetraaz.github.io/` if named `roheetraaz.github.io`).
