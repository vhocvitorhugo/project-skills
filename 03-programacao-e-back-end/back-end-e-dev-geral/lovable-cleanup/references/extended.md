# Conteúdo modularizado

```html
<meta property="og:image" content="/og-image.png" />
<meta property="og:url" content="https://your-domain.com" />
<meta property="og:title" content="Your Real Title" />
```

---

### Area 12 · Git config

<!-- security-allowlist: grep and ls on local git config, read-only -->
```bash
grep -in "lovable" .gitignore
ls .git/hooks/
```

Inspect Lovable-specific entries/hooks. Preserve secret/build ignores, license notices and useful safety hooks; remove only confirmed obsolete behavior.

---

### Area 13 · Unused dependencies

**Step 1 — Map what's actually imported**

<!-- security-allowlist: grep over source files, read-only, writes to private temp dir only -->
```bash
tmpdir="$(mktemp -d "${TMPDIR:-/tmp}/lovable-cleanup.XXXXXX")" || exit 1
grep -rh "from [\"']@radix-ui/" src/ --include="*.tsx" --include="*.ts" \
  | grep -oP "from [\"']\K@radix-ui/[^\"']+" | sort -u > "$tmpdir/radix-used.txt"

grep -rh "from [\"']@/components/ui/" src/ --include="*.tsx" \
  | grep -oP "from [\"']\K@/components/ui/[^\"']+" | sort -u > "$tmpdir/shadcn-used.txt"
```

**Step 2 — Diff against installed**

<!-- security-allowlist: grep and diff on local package.json and private temp files, read-only -->
```bash
grep -oP '"@radix-ui/[^"]+' package.json | tr -d '"' | sort > "$tmpdir/radix-installed.txt"
diff "$tmpdir/radix-installed.txt" "$tmpdir/radix-used.txt"
```

**Step 3 — Bulk remove & verify**

<!-- security-allowlist: npm uninstall removes unused local packages, no network mutation -->
```bash
npm uninstall @radix-ui/react-accordion @radix-ui/react-alert-dialog  # etc.
npm run build
```

---

### Area 14 · Generic Lovable artifacts

- `components.json` — verify `style`, `baseColor`, and `aliases` match the real project
- `eslint.config.js` — usually standard; quick scan only

<!-- security-allowlist: grep on config files, read-only -->
```bash
grep -in "lovable" components.json eslint.config.js
```

---

### Area 15 · Favicon removal & stale CDN caches (Vercel)

Lovable ships a default `favicon.ico` that browsers auto-request from site root
and that can remain visible after cleanup through browser or CDN caching. Handle
the four steps — replace the path, link all icon flavours, keep unversioned icon
URLs revalidatable, and verify after deploy — then purge the confirmed Vercel
project cache only if the live response stays stale. Full commands/JSON live in
[references/favicon-vercel-cleanup.md](references/favicon-vercel-cleanup.md).

---

## Master Scan Command

<!-- security-allowlist: recursive grep across project directory, read-only, no network -->
```bash
rg -l -i "lovable|lovable-tagger|lovable\.dev" --glob "!node_modules/**" --glob "!.git/**" --glob "!dist/**" --glob "!build/**" .
```

---

## Examples

### Example 1: Full audit from scratch

```
User: I just exported my project from Lovable. Clean it up.

Agent:
1. Runs master scan — finds 23 matches across 8 files
2. Uninstalls lovable-tagger, renames package.json "name"
3. Strips vite.config.ts of componentTagger
4. Updates index.html title, removes generator comment
5. Flags 4 markdown docs for deletion, skims each first
6. Produces cleanup report
```

### Example 2: Targeted dep pruning only

```
User: Just prune the unused Radix packages from my Lovable project.

Agent:
1. Runs grep diff (Area 13 only)
2. Identifies 18 unused @radix-ui packages
3. Confirms each candidate including indirect/dynamic imports, then removes only unused packages
4. Runs npm run build to verify — passes clean
```

---

## Best Practices

- ✅ **Do:** Inspect source/config imports before removing dependencies
- ✅ **Do:** Skim Lovable-generated docs before deleting — may contain useful arch notes
- ✅ **Do:** Verify `npm run build` passes after every batch of changes
- ✅ **Do:** Replace favicons at the existing paths (Area 15), then verify the
  live response and purge only the confirmed project if it remains stale
- ✅ **Do:** Deploy replacement favicon content and cache headers in the same commit
- ✅ **Do:** Replace OG image before launch — it directly affects social sharing previews
- ❌ **Don't:** Remove `@radix-ui/react-slot` — it's an indirect dep of most shadcn components
- ❌ **Don't:** Leave empty env vars like `LOVABLE_PROJECT_ID=` — delete the whole line

---

## Limitations

- This skill does not create or source real brand assets (favicons, OG images). Area 15
  generates a transparent placeholder ICO only — the user must supply genuine artwork.
- Dep pruning (Area 13) is a candidate audit, not proof of safety — some Radix packages are indirect deps
  not caught by a direct `grep`. Always verify with `npm run build`.
- The skill does not modify `components.json` aliases automatically — it only scans and
  flags mismatches for the user to fix manually.
- Does not cover Lovable-specific backend integrations (Supabase row-level security, edge
  functions) — those require separate review.

---

## Troubleshooting

### Problem: Build fails after removing Radix packages

**Symptoms:** Module not found error for a `@radix-ui/*` package  
**Solution:** Re-add the missing package. Open `src/components/ui/*.tsx` and search for
the `from '@radix-ui/...'` import to find which component depends on it.

### Problem: lovable-tagger still in lockfile after uninstall

**Symptoms:** `grep "lovable-tagger" package-lock.json` returns results  
**Solution:** Check direct/transitive dependency references, workspaces and package-manager consistency. Use its supported uninstall/lockfile update; preserve the lockfile and investigate remaining references before any clean reinstall.

### Problem: Generic title still showing in browser after updating index.html

**Symptoms:** Browser tab shows "Lovable" or "Vite App" despite edits  
**Solution:** Check for a `<Helmet>` or `<Head>` component in `src/App.tsx` or a layout
wrapper — React-level title tags override `index.html` at runtime.

### Problem: Old favicon still serving after deletion (Vercel)

**Symptoms:** `curl -sI https://<domain>/favicon.ico` returns the old ETag with
`x-vercel-cache: HIT` after the replacement deployment.
**Solution:** Overwrite `public/favicon.ico` with replacement content (a transparent
1×1 ICO if no real asset yet), verify the custom domain, then use the explicit
Vercel CDN purge only if the response remains stale — see Area 15.

---

## Related Skills

- `@vite-config` — Vite configuration best practices
- `@shadcn-setup` — shadcn/ui installation and customization
- `@react-cleanup` — general React project hygiene

---

## Additional Resources

- [Lovable docs](https://docs.lovable.dev)
- [shadcn/ui component list](https://ui.shadcn.com/docs/components)
- [Radix UI primitives](https://www.radix-ui.com/primitives)
- [agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

---

## Output Format

After completing the audit, produce a cleanup report:

```
## ✅ Cleaned
<list of changes made>

## ⚠️ Needs your input
<items needing a decision — brand assets, project name, domain>

## 🗑️ Deferred (safe to do later)
<e.g. unused dep pruning, OG image swap>
```

---

*Made with [agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) · author: [whoisabhishekadhikari](https://github.com/whoisabhishekadhikari)*

## Audit limits and authority

Fixed README line numbers and import greps are hints, not deletion rules. Include dynamic imports, CSS/assets, workspaces, tests and package metadata before pruning; a passing build alone does not establish runtime behavior or license clearance. Preserve third-party copyright/license and contributor attribution even when changing product branding. GNU `grep -P` examples require GNU grep and can miss imports; use an available parser/search tool and review candidates. Package-manager removal can execute lifecycle scripts or access the network: inspect scripts and use the project’s dependency policy. Do not expose secret values in scan results; filename-only matching avoids the incomplete redaction pattern. Back up replaced assets and review the diff before deployment or cache purge. The favicon helper overwrites the selected regular file atomically; its checks assume a trusted, non-concurrently-mutated directory and are not a race-proof hostile-filesystem sandbox. Link SVG/Apple icons only when those files actually exist; verify response bytes as well as headers.
