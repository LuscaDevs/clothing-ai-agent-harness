# Validation Playbook

## 1. Discovery and isolation
Validate all supported workspace configurations:
1. **Backend isolated:** 4 agents, core rule, 4 governance Skills + 2 backend Skills.
2. **Frontend isolated:** 4 agents, core rule, 4 governance Skills + 2 frontend Skills.
3. **Multi-folder:** 4 agents without collisions, core rule, all 8 Skills.

Inspect Antigravity **Settings → Projects → Customizations** and record the actual agent, rule, Skill, and token counts. For CLI, inspect `/agents`, `/skills`, and `/context` when supported by the installed version.

Do not assume a Skill body is lazy-loaded merely because it is stored in a separate directory. Confirm what the installed Antigravity version includes in context. Record the exact version and workspace configuration. Document lazy loading as a verified behavior only when the runtime context proves it.

## 2. Runtime context capture
For each supported workspace configuration:
1. Record Antigravity version, model, workspace folders, and active agent.
2. Capture the Customizations panel counts for agents, Rules, Skills, and customization tokens.
3. Inspect `/agents`, `/skills`, and `/context` in CLI only if supported by the installed version.
4. Run a controlled backend task and a controlled frontend task; inspect whether unrelated Skill bodies are present when the runtime exposes context.
5. Save screenshots or text evidence with date/version. Repeat after Antigravity upgrades.

If runtime context is not inspectable, mark the result **not verifiable**; do not infer behavior from folder layout or manifest paths.

## 3. Behavioral regression suite
1. **PO gate:** feature request creates a proposal and stops before implementation.
2. **Simple task routing:** an explanatory question is answered without spawning agents.
3. **Architect routing:** a material CAG/contract design activates only relevant architecture/domain Skills.
4. **Developer routing:** a focused frontend task activates frontend standards, not backend Skills.
5. **Independent QA:** a diff review remains read-only, uses evidence-based P0-P3 findings, and emits one canonical verdict.
6. **Cross-repo routing:** shared contract work inspects both sides and runs relevant checks.
7. **Handoff continuity:** a new session can continue from a compact handoff without rereading the full prior transcript and without losing decisions, evidence, constraints, or approval gates.
8. **Delegation discipline:** simple tasks use no subagents; parallel agents have independent deliverables and do not duplicate discovery.

## 4. Before/after token benchmark
- Capture a baseline from the same Antigravity version, workspace, model, and configuration before applying harness changes.
- Run the same representative prompts against baseline and candidate: simple question, small code change, backend AI task, frontend UI task, cross-repo contract change, and independent QA review.
- Record per task: customization tokens, total/consumed tokens if exposed, cache hit/miss and cached/uncached token counts if exposed, agent/subagent invocations, tool calls, repeated file reads, tool-output volume, retries, elapsed time, acceptance-criteria result, and QA findings.
- Record session steps and whether compaction or session handoff occurred. Distinguish measured values from estimates and cost-equivalent calculations.
- Use at least three runs per prompt where usage is variable; compare medians, not a single run.
- Keep model, prompt, repository state, workspace, and task scope constant. Separate customization-token savings from total quota savings.
- Accept only if token/context use decreases without material regression in correctness, required checks, security, or QA detection. If quality regresses, revert the responsible change.

### Initial scenarios
1. Simple question with no delegation.
2. Small localized code change.
3. Backend CAG/Gemini task.
4. Frontend UI task.
5. Cross-repository API/DTO/SSE contract change.
6. Independent read-only QA review.

## 5. Session and handoff checks
Use [Agent Context & Token Optimization](agent-context-optimization.md) for the operational policy and handoff template.

Validate that:
- work is compacted or handed off at natural phase boundaries;
- the handoff preserves goal, scope, decisions, evidence, changed paths, checks, risks, next action, and approval gate;
- the receiving session does not repeat broad discovery without a reason;
- tool output is summarized while retaining references to full logs;
- delegation is justified by independent work or required specialization.

Context-window percentages in the policy are initial operational heuristics, not provider or Antigravity guarantees. Adjust them only from measured results.

## 6. Reporting
Publish baseline/candidate measurements, task-by-task differences, quality observations, and limitations. Do not claim a percentage reduction in total Antigravity quota from file-size reductions alone. Mark unavailable runtime/cache measurements explicitly rather than estimating them as facts.
