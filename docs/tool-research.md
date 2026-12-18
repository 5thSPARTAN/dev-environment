# Coding tools and skill stacks: initial research

Research recorded 2026-12-17 Pacific. Documentation review only: no candidate installed, no benchmark run, no claim of a definitive popularity ranking. Recommendations below are judgments for a small, no-new-spending remote environment, not adopted installation decisions.

## Names and categories

| Name | Identified source and role | Initial recommendation |
|---|---|---|
| Ponytail | `DietrichGebert/ponytail`: simplicity/reuse rules plus review and audit skills. It explicitly keeps validation, security and relevant tests rather than minimizing code at any cost.[1] | Optional lightweight experiment; compare against existing instructions before adding another policy layer. |
| OmniRoute | `cheaper-inference/OmniRoute`: model gateway, provider routing, quota tracking and fallback. Its advertised free-token aggregate is not an individual allowance; provider accounts, terms and quotas still apply.[2] | Separate bounded background-capacity trial, not a prerequisite for editing code. No subscription or paid-key fallback for background work. |
| Graphify | `Graphify-Labs/graphify`: navigable codebase knowledge graph. Code AST extraction is local/deterministic; semantic processing of docs and media uses the assistant model or a configured API.[3] | Trial only on a representative repository once navigation is a real problem. Do not bulk-index private material by default. |
| agent-skills | Assuming `addyosmani/agent-skills`: engineering lifecycle skills covering specification, planning, implementation, tests, review, accessibility and shipping.[4] | A coherent alternative baseline; not another complete process to stack on top of several others. Exact repository identity needs confirmation if a different agent-skills collection was intended. |
| gstack | `garrytan/gstack`: opinionated workflow with idea review, code review, QA and shipping; includes real-browser testing.[5] | Useful when browser QA and a more integrated delivery workflow are needed. Review external-model settings first.[10] |
| pstack | Lauren Tan/poteto's collection inside `cursor/plugins/pstack`: investigation, reproduction, verification and parallel engineering workflows. An official Claude Code adapter is documented; Cursor-only features are not all portable.[6] | Alternative rigorous workflow, not a reason to buy Cursor. Avoid default parallel/model-panel adoption before measuring budget and compatibility. |
| Matt Pocock / “MStack” | Official source is `mattpocock/skills`, presented as small composable engineering skills, including requirements interviews, documented decisions, ticket decomposition and implementation.[7] | Preferred initial source to evaluate selectively because explicit decisions and small composable workflows support user control. “MStack” is not treated as a verified official repository name. |
| Karpathy-inspired guidelines | `multica-ai/andrej-karpathy-skills` is a community-maintained collection explicitly derived from Karpathy's observations, not proof of a Karpathy-authored stack. It emphasizes assumptions, simplicity, surgical edits and verifiable goals.[9] | Useful principles, but largely overlapping with other simplicity/engineering rules. Not automatically another plugin to install. |
| Exact “astack” match | `ADWilkinson/astack` identifies its author as Andrew Wilkinson. It packages product development, design, verification and shipping skills.[12] | Do not silently substitute it for the user's claimed Karpathy stack. Obtain the original link/post to resolve that attribution. |

## Budget and privacy gates

OmniRoute's strict-zero-cost documentation describes an opt-in policy that is off by default. Its distinction between free catalog classification and actual safe allowance is important; the documentation is not an independent guarantee that every route or account is free.[11] Any trial must use approved providers, a small exact allowlist, separate background credentials and a tested refusal when no permitted capacity remains. Never extract subscription tokens to turn them into generic gateway keys.

gstack's privacy page says telemetry is opt-in/off by default, but outside second-model reviews are enabled by default when the other coding CLI is signed in. Such reviews send relevant review material to that provider using the existing login.[10] Disable external review until the owner approves both the data boundary and quota use. Open-source software does not itself provide model entitlement or unlimited inference.

The small-code benefits claimed by Ponytail and review-quality claims in stack READMEs are maintainer claims, not measurements reproduced on this host.[1][5] Evaluate a minimal workflow on actual work rather than adopting every available prompt pack.

## Proposed order and acceptance tests

1. Complete basic remote access, shared workspace, one persistent-session workflow and backup/restore independently of any skill pack.
2. Selectively evaluate Matt's requirements/documentation and implementation flow, or one alternative baseline—not all of them at once.[7]
3. Use one small representative task with explicit success criteria. Compare clarity, changed files, tests, user intervention and quota use against the existing workflow.
4. Add gstack QA or Graphify only if a measured workflow problem calls for it.[3][5]
5. Evaluate free/local background routing separately. Exhaustion must stop or checkpoint jobs, never silently consume protected subscriptions or paid APIs.

This is documentation research, not an installation/security audit of the candidate code. ARM compatibility, installer changes, runtime overhead, authentication and real task performance still require a bounded test before adoption.

## Source dates

The project READMEs and gstack privacy page used here are undated as documents; the recording date above is not their publication date. OmniRoute's strict-zero-cost page displays `lastUpdated: 2026-08-20`; its README separately labels its free-tier catalog audit `2026-12-16`.[2][11] Search snippets and star counts were not used as proof of performance or a top-four ranking.

## Sources

[1] https://github.com/DietrichGebert/ponytail
[2] https://github.com/cheaper-inference/OmniRoute
[3] https://github.com/Graphify-Labs/graphify
[4] https://github.com/addyosmani/agent-skills
[5] https://github.com/garrytan/gstack
[6] https://raw.githubusercontent.com/cursor/plugins/main/pstack/README.md
[7] https://github.com/mattpocock/skills
[9] https://github.com/multica-ai/andrej-karpathy-skills
[10] https://github.com/garrytan/gstack/blob/main/docs/privacy.md
[11] https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.56/docs/routing/STRICT_ZERO_COST.md
[12] https://github.com/ADWilkinson/astack