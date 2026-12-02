# Conteúdo modularizado

    <source media="(prefers-color-scheme: light)" srcset="banner-light.svg?v=1">
    <img src="banner.svg?v=1" width="100%" alt="Hero Banner">
  </picture>

  <br><br>

  <!-- Lanyard ID Badge & Capabilities Orbit -->
  <p align="center">
    <img src="lanyard.svg?v=1" width="41%" alt="ID Badge">
    <img src="stack.svg?v=1" width="57%" alt="Tech Orbit">
  </p>

</div>

---

### ⚡ About Me
> **[Your Role / Identity Headline]**  
> [Concise 2-sentence summary of your specialization, experience, and passions].

- 🤖 **Current Focus:** [Core projects or frameworks]
- 🎓 **Education & Mentorship:** [Courses, teaching, or open source curricula]
- 💬 **Ask Me About:** [Key technical domains]

---

### 🚀 Featured Engineering Projects

| Repository | Focus & Capabilities | Tech Stack | Link |
| :--- | :--- | :--- | :---: |
| [**Project 1**](https://github.com/user/project1) | Brief high-impact description of the problem solved. | `Python` `AI` `Docker` | [**Explore Repo →**](https://github.com/user/project1) |
| [**Project 2**](https://github.com/user/project2) | Educational tutorial or platform tool. | `TypeScript` `Playwright` | [**Explore Repo →**](https://github.com/user/project2) |

---

### 🐍 Contribution Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/<USER>/<USER>/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/<USER>/<USER>/output/github-contribution-grid-snake.svg">
    <img src="https://raw.githubusercontent.com/<USER>/<USER>/output/github-contribution-grid-snake.svg" alt="Contribution Snake" width="100%">
  </picture>
</div>

---

### 📫 Connect & Collaborate

<p align="center">
  <a href="https://linkedin.com/in/<username>"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  &nbsp;&nbsp;
  <a href="mailto:<email>"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  &nbsp;&nbsp;
  <a href="https://github.com/<username>"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>
```

---

## Critical Rules & Technical Gotchas

### 1. The GitHub CDN Cache-Busting Rule (`?v=1` ➔ `?v=2`)
* GitHub can proxy and cache externally hosted images through Camo (`camo.githubusercontent.com`).
* **Symptom**: You update an SVG file, push to GitHub, and the profile displays the old version.
* **Fix**: Always append a query version parameter to local links in `README.md` (`banner.svg?v=1`). Whenever you edit an SVG, bump the parameter (`?v=2`).
* **Order of Operations**:
  1. Commit and push the updated SVG files first.
  2. Commit and push the `README.md` with the bumped version number second.

### 2. Base64 Image Encoding (PNG over WebP)
* When embedding portraits, cutouts, or textures into an SVG via `<image href="data:image/png;base64,..." />`, always use **PNG** format.
* Safari (especially on iOS / older macOS) fails to decode Base64 WebP inside standalone SVGs.

### 3. XML Entity Escaping
* Standalone SVGs are strictly parsed as XML documents.
* Escape ampersands and less-than signs in XML text/attributes; greater-than usually need not be escaped except in restricted sequences. XML comments cannot contain `--`. CSS inside XML style text still needs escaping or CDATA.
* Always escape them (`&amp;`, `&lt;`, `&gt;`) or wrap `<style>` blocks in `<![CDATA[ ... ]]>`.

### 4. Generous Text Reveal Windows (No Font Clipping)
* Operating systems compute font line-heights and ascender/descender metrics differently (macOS vs Windows vs Linux).
* When creating typing reveal clipping paths (`<clipPath>`), ensure height and padding around the text are generous (at least 8–12px padding above and below) so letters like `g`, `y`, `p`, and `j` are never sliced off.

### 5. Fallback States for Animation-Disabled Environments
* Some clients disable CSS animations (e.g. `prefers-reduced-motion` or static vector viewers).
* Define a complete visible static state, then animate from it. `animation-fill-mode` alone does not disable motion. Add `@media (prefers-reduced-motion: reduce)` rules to disable CSS animations; SMIL requires its own static fallback/version.

### 6. Unique ID Namespacing
* If multiple SVGs share identical gradient IDs (e.g. `<linearGradient id="bg-grad">`), IDs can collide when SVGs are inlined into one document; separate `<img>` documents isolate them.
* Namespace all IDs per file: e.g. `banner-bg-grad`, `lanyard-card-grad`, `orbit-core-grad`.

---

## Limitations

- **No Arbitrary Script Execution**: GitHub's HTML sanitizer permanently strips inline `<script>` tags, event listeners (`onclick`), and external JavaScript libraries; interactive games or dynamic DOM manipulation within markdown are not supported.
- **Camo CDN Caching**: Dynamically updated external SVGs may experience caching delays unless appropriate `Cache-Control` headers are served or query parameters are bumped.
- **Rendering Performance**: Large numbers of complex SVG filter primitives (e.g., `<feGaussianBlur>` with high radius) or deeply nested SMIL loops can increase client CPU and battery usage on mobile devices.

---

## Security & Safety Notes

- When using GitHub Actions to push generated assets to a profile repository, grant least-privilege token permissions (`contents: write`).
- Verify third-party action SHAs and avoid exposing private tokens or email addresses in public SVG configs.

---

## Checklist for Production Release

- [ ] Repository created with exact username match (`username/username`).
- [ ] Character image generated with high contrast and transparent/white background.
- [ ] `banner.svg` and `banner-light.svg` tested locally in both dark and light modes.
- [ ] All SVGs validated through an XML parser with 0 syntax errors.
- [ ] All IDs in SVGs properly namespaced to prevent style collisions.
- [ ] Write permissions limited to the generation job; repository branch rules and third-party action revisions reviewed before enabling the workflow.
- [ ] Contribution workflow executed successfully and `output` branch populated.
- [ ] Version query parameter (`?v=1`) verified on all image links in `README.md`.
- [ ] Profile links (LinkedIn, Email, featured repos) verified with active URLs.

---

## Related Skills

- `@github-presence` — Comprehensive README structure, SEO, and discoverability.
- `@github-actions` — Building and debugging automated CI/CD workflows.

The SVG prompts are design specifications, not bundled working assets. Test through the hosted README image path, not only a locally opened SVG. Keep descriptive alt text and a static readable fallback. Do not fabricate clearance, employment or contribution claims. The city example writes to its current branch and may be blocked by protection; publish generated assets through an approved branch/PR workflow instead of weakening protection. Review each pinned third-party action and its output paths before granting write access; a pinned SHA alone is not a safety audit.
