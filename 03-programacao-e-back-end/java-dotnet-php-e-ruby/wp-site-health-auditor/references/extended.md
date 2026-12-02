# Conteúdo modularizado

wp option get home
```
Both must be `https://`. Also check for mixed-content (http:// hardcoded in content/theme). Confirm a full
database backup exists, then dry-run before applying for real:
```
wp search-replace 'http://olddomain.com' 'https://olddomain.com' --dry-run
```
Only remove `--dry-run` after the user has reviewed the dry-run output and confirmed the replacement count
and matched rows look correct.

## Phase 4 — What NOT to invent

- There is no `wp site-health` WP-CLI command in WordPress core as of this writing — don't fabricate one.
  Fixes are applied via the specific commands above, not a single audit-and-fix CLI call.
- Don't claim a fix is complete without the user (or a re-run of Site Health) confirming it — server-level
  changes (Tier 2) especially can silently fail to apply depending on host restrictions.
- Don't guess PHP/server values (current `upload_max_filesize`, cache backend availability, etc.) — ask or
  have the user check `phpinfo()` / host panel rather than assuming common defaults are in place.
- Don't skip or shortcut the Safety section for any reason, including "it's a small change" — file
  corruption risk doesn't scale with edit size; a single dropped semicolon in `wp-config.php` is as fatal
  as a large edit.

## Phase 5 — Output format

Give the user:
1. **Triage table**: item | category | tier | one-line fix summary
2. **Tier 1 fixes**: execute directly (with confirmation + backup for deletions), show before/after
3. **Tier 2 fixes**: exact snippet + exactly where it goes + backup command + lint/verify command + rollback
   command + note that a host restart or support ticket may be required; don't mark these "done" until the
   user confirms the site still loads
4. **Tier 3 / unrecognized items**: one line each, informational only
5. Recommend re-running Site Health after Tier 1/2 changes to confirm the yellow items clear.

Keep the whole response scannable — this is a punch list, not an essay. Use the table + short recipe
blocks above, not prose paragraphs, unless the user asks for more explanation on a specific item.

## Examples

### Example: Site Health reports "You should use a persistent object cache"

1. Triage → Tier 2 (requires Redis/Memcached at server level)
2. Ask the user to check with their host whether Redis is available
3. If yes, run:
   ```
   wp plugin install redis-cache --activate
   wp redis enable
   ```
4. Verify: `ls wp-content/object-cache.php` exists
5. Re-run Site Health to confirm the item clears

### Example: Site Health reports "Your site is not set to output debug information"

1. Triage → Tier 1 (safe, reversible via wp-config.php)
2. Back up `wp-config.php`:
   ```
   umask 077
   backup_dir="../wp-site-health-backups/$(date +%Y%m%d-%H%M%S)"
   mkdir -p "$backup_dir"
   cp -p wp-config.php "$backup_dir/wp-config.php"
   ```
3. Edit and lint:
   ```php
   define( 'WP_DEBUG', false );
   define( 'WP_DEBUG_DISPLAY', false );
   ```
4. Verify `php -l wp-config.php` passes
5. Confirm the site homepage + wp-admin still load

## Best Practices

- ✅ Back up the specific file before every edit — `cp` takes seconds, restoring a dead site takes hours
- ✅ Change one thing at a time and verify the site loads between each change
- ✅ Always run `php -l` after editing `wp-config.php` before reloading the site
- ✅ Run `wp search-replace` with `--dry-run` first and show the output to the user
- ❌ Never batch multiple Tier-2 file edits into one pass — you won't know which change broke the site
- ❌ Never skip the backup step, even for a one-line comment change

## Reference

`references/catalog.md` — extended list of less-common Site Health items (SEO category items like llms.txt
generation, Privacy items, rarer Security items) with the same tier classification, for reports that
include items not covered above.

## Common Pitfalls

- **Treating every yellow item as actionable** — Some recommended improvements (e.g. persistent object cache) are host-level and may not be fixable. Always triage by tier before acting.
- **Changing permalinks without a redirect plan** — Flipping to "Post name" on an indexed site breaks every existing URL. Always plan 301 redirects first.
- **Using `ini_set()` for upload limits** — `upload_max_filesize` and `post_max_size` are `PHP_INI_PERDIR`; `ini_set()` silently fails. Use `php.ini`, `.htaccess`, or `.user.ini` instead.
- **Skipping the dry-run on `wp search-replace`** — A wrong pattern can corrupt serialized data. Never run it without `--dry-run` first.
- **Installing two caching plugins** — Stacking page cache plugins causes conflicts and obscure bugs. If one is already active but not detected, debug it rather than adding another.

## Limitations

- Cannot execute anything itself against a live site — every WP-CLI/PHP snippet is drafted for the user or
  their host to run; this skill has no shell access to the user's actual server.
- Cannot verify current PHP/server values (upload limits, cache backend availability, HTTPS status) —
  relies on what the user reports back after checking their authenticated host panel or private diagnostic output.
- Does not cover multisite-specific Site Health variations or WooCommerce-specific health checks; both add
  extra items this skill's recipe list doesn't include.
- The item catalog (main file + `references/catalog.md`) reflects WordPress core's Site Health checks as of
  mid-2026 — item titles/wording can change across core versions, so an unmatched item should be reported
  as unmatched, not force-fit to the closest recipe.
- Does not replace a full security audit or compromise scan — Site Health flags configuration hygiene
  issues, not signs that a site has already been broken into.

## Related Skills

- `@security-hardening` — For deeper WordPress security audits beyond Site Health's surface checks
- `@wp-performance` — For targeted performance optimization after Site Health flags are resolved

## Diagnostic and change limits

The bundled catalog mixes WordPress core checks, possible plugin checks and invented titles; identify the actual report producer/version before applying a recipe. Do not interpret session-token metadata size as password strength. Never publish a phpinfo page, debug log or backup; the relative parent backup path is not proof it is outside every served document root. Resolve a private backup location and retain verified restore access. Lint a staged config then replace atomically; a live file edit is exposed before a later lint check. apachectl configtest may not parse per-directory .htaccess.

Verify actual admin/server tools and user authorization rather than claiming universal shell availability or inability. Page/object caches need authenticated-user/cart/checkout exclusions and tenant-safe keys. Indexing flags are not access controls and must not expose staging/private sites. wp-config constants must be edited once, not appended as duplicates. No site, database, backup, plugin or configuration change was executed.
