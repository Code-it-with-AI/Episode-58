# README linking conventions

How the README/ACRONYMS link system works in this repo, and the rules for
keeping it consistent.

## Structure

- `ACRONYMS.md` — glossary of every acronym/initialism/shorthand used in the
  README (MoE, KV cache, t/s, MiB, GiB, 131K/262K/524K/1M, NVFP4, YaRN, QSA,
  PLE, MTP, INT8, VRAM, DLLs, ZIP, PATH, REST, CRUD, LRU, TCP, HTTP, MCP,
  MSSQL, CSV, API, CLI, CUDA, GPU, RAM, LAN, EF, UI, DFlash 2). Carl chose to
  keep ALL definitions even after the December 9 trim removed prose that used
  some of them (e.g. HTTP, MSSQL, MCP, TCP, LAN, ZIP, DLL, PATH no longer
  appear in the README).
- Each glossary term cell starts with a GitHub custom anchor
  `<a name="slug"></a>` so links can jump to the definition. Slugs are
  kebab-case: `#kv-cache`, `#k-m` (shared by 131K/262K/524K/1M), `#t-s`,
  `#gib`/`#mib`, `#dflash-2`, etc.
- README links EVERY case-sensitive whole-word prose occurrence of a defined
  term: `[Term](ACRONYMS.md#slug)`. Do not link inside fenced code blocks,
  inline code, URLs, or existing link text.

## Rules for future edits

1. New prose containing a defined term → link every occurrence the same way.
2. New defined term → add an anchored row to ACRONYMS.md and link README uses.
3. Verify with the GitHub markdown API before committing:
   `gh api --method POST markdown --raw-field mode=gfm -F text=@<file>`
   (write markdown to a temp file; direct here-string passing fails).
   Note: code blocks render with syntax-highlight spans, so literal text like
   `@echo off` may not appear verbatim in the HTML.
4. Working tree is CRLF (`core.autocrlf=true`); committed blobs are LF. If a
   script writes the file, convert back to CRLF afterwards.

## Scan/linking quirks (PowerShell)

- `@($a, $b + $c)` parses as `@($a,$b)+$c` — parenthesize sums.
- `-match` is case-insensitive; use `-cmatch` for term matching.
- Track fenced code blocks (```` ``` ```` toggle) — per-line inline-code
  regexes do not protect multi-line blocks.