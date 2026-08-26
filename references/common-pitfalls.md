## Common Pitfalls

1. **Missing admitted harness surface** — A project proves a Cursor/Claude/etc.
   reader but its fitted registration/entry is absent → that harness never
   discovers the formal owner. The opposite error is emitting every harness
   without evidence and imposing permanent maintenance cost.
2. **Wrong routing carrier** — A routed shell says only "go read SKILL.md"
   without the generated `routing.yaml` bootstrap, or a direct project gains an
   empty manifest merely for uniformity → either recovery breaks or false
   machinery appears.
3. **Vague / wrong-scope description** — Description is passive, wrong-language, too narrow ("fix bug" only), or bloated with every workflow keyword → skill misses natural requests or over-fires; keep description domain-level and route tasks in SKILL.md
4. **Stored but not activated — or activated but inert** — Costly pitfall recorded in `references/` but not surfaced in an owning workflow checkpoint or canonical route when task selection changes → future agents still miss it. Subtler form: it *is* on the route and gets read, but it's "correct but inert" — written as a background fact, not as a next action — so the agent reads it and proceeds unchanged. Reachable ≠ useful; the entry must change what the agent does, not merely be present and correct
5. **Completion responsibility lost during materialization** — Agent considers
   itself "done" after main work even though the admitted workflow/Closure owner
   requires fitted verification or AAR. A simple workflow may own that behavior
   inline; an independent `task-closure.md` is not required merely for form.
   Pure Q&A/read-only tasks remain exempt.
6. **Project-specific records** — Lessons written as project narratives ("in our product module, we found…") instead of reusable knowledge → useless outside current context; apply generalization rule before recording
7. **No SessionStart hook on long sessions** — `/clear` or `/compact` silently drops SKILL.md from context; agent loses all routing and protocol awareness without the user noticing → install SessionStart hook if your harness supports it (see [references/thin-shells.md § SessionStart Hook](thin-shells.md#sessionstart-hook-optional))
8. **Route skipping in multi-task sessions** — Agent reads SKILL.md for the first task, then skips re-reading for subsequent tasks in the same session ("I already know the rules"). New tasks may match different routes; context may have been compressed. Result: agent works from partial/stale memory, misses critical rules, debugs in wrong direction for hours → SKILL.md template ships a tiered Session Discipline (re-match the route every task; re-read files only on route-change or compaction — cheap re-match catches different routes without re-reading everything); all shells carry the trigger
9. **Missing or performative Task Anchor / long-task drift** — Agent starts a non-Simple task without a stable Goal/Done When, invents them only at the end, or dumps a fixed labeled block that duplicates the native Plan → use `templates/skill/workflows/task-execution.md`; keep the Anchor as runtime state, present only useful alignment, and run `reboot-check.md` before final validation/commit if the original constraints are no longer fresh
10. **Imagined-pain engineering** — Agent 提议加任何机制(规则/脚本/文件结构/模板章节)前没反问"这解决的是真痛点还是脑补":为未发生的失败加保险、为想象用户预建脚手架、为不存在的协议加 marker / 监控、给假设的"agent 偏差"立规矩。✓ Check:能给一个具体场景(file+line / commit / session)证明这事真发生过吗?给不出 → 不上。Historic: 5 ghost scripts (砍 2026-05-19), dossier schema (砍 2026-05-19), reflection-first mode shift (弃 2026-05-20), observations 日志 (拒上 2026-05-20)
