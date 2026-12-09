# AI Current — Episode-58

Checkpoint of the current and last task only. Keep small.

## Current task (2026-12-09) — done

Carl: "Remove all the details of our tests. Only show what we did and the results. I don't want to overwhelm the reader with erroneous information." His scope answer: "Keep the Qwen 4 background, the context and the scripts and batch file. Remove the other details." + keep all glossary definitions. Executed: README cut 406→208 lines. Removed sections: Installation and reproduction, LAN and Copilot CLI, Basalt documentation findings, GPU telemetry under load, Reproduce the extended test, Remaining validation and recommendation, Next steps bullets. Kept: intro, Qwen4 background, Test Summary, Hardware, Measured performance, GPU memory, Startup batch file (promoted ###→##), Reusable benchmark, extended-experiments intro + Idle/Long-context results, Conclusion (re-homed from Next steps under its own ## heading). Three light in-section trims: dropped earlier informal 504/536.4 t/s readings from Measured performance; dropped Basalt startup-allocation sentence from GPU memory; replaced the 262K script-bug paragraph with a one-sentence rejection note. Verified via /markdown API: 9 h2 + 2 h3, 6 tables, 3 code blocks, 104 acronym links, 6 charts, no dangling references. Working tree uses CRLF (autocrlf=true); my LF write was converted back.

## Last task (2026-12-09) — done

Linked ALL instances of defined terms in README (185 links), plus anchors so clicked terms jump to their definition. Durable conventions in memory/readme-linking.md.