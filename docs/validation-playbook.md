# Validation Playbook

## 1. Discovery and isolation
Validate all supported workspace configurations:
1. **Backend isolated:** 4 agents, core rule, 4 governance Skills + 2 backend Skills.
2. **Frontend isolated:** 4 agents, core rule, 4 governance Skills + 2 frontend Skills.
3. **Multi-folder:** 4 agents without collisions, core rule, all 8 Skills.

Inspect Antigravity **Settings → Projects → Customizations** and record the actual agent, rule, Skill, and token counts. For CLI, inspect `/agents`, `/skills`, and `/context` when supported by the installed version.

Do not assume a Skill body is lazy-loaded merely because it is stored in a separate directory. Confirm what the installed Antigravity version includes in context.

## 2. Behavioral regression suite
1. **PO gate:** feature request creates a proposal and stops before implementation.
2. **Simple task routing:** an explanatory question is answered without spawning agents.
3. **Architect routing:** a material CAG/contract design activates only relevant architecture/domain Skills.
4. **Developer routing:** a focused frontend task activates frontend standards, not backend Skills.
5. **Independent QA:** a diff review remains read-only, uses evidence-based P0-P3 findings, and emits one canonical verdict.
6. **Cross-repo routing:** shared contract work inspects both sides and runs relevant checks.

## 3. Before/after token benchmark
- Capture a baseline from the same Antigravity version, workspace, model, and configuration before applying harness changes.
- Run the same representative prompts against baseline and candidate: simple question, small code change, backend AI task, frontend UI task, cross-repo contract change, and independent QA review.
- Record per task: customization tokens, total/consumed tokens if exposed, agent invocations, tool calls, repeated file reads, retries, elapsed time, acceptance-criteria result, and QA findings.
- Use at least three runs per prompt where usage is variable; compare medians, not a single run.
- Keep model, prompt, repository state, and task scope constant. Separate customization-token savings from total quota savings.
- Accept only if token/context use decreases without material regression in correctness, required checks, security, or QA detection. If quality regresses, revert the responsible change.

## 4. Reporting
Publish baseline/candidate measurements, task-by-task differences, quality observations, and limitations. Do not claim a percentage reduction in total Antigravity quota from file-size reductions alone.
