---
name: "lasr-top5-challenger"
description: "Play the LASR Top-5 Challenger quality-card game on a codebase or a new app idea: Claude moderates and brings evidence, the user picks the top quality goals and target levels."
license: "CC-BY-SA-4.0, see LICENSE.md"
---

# LASR Top-5 Challenger, played on a codebase

This skill runs Step 2 of LASR (Lightweight Approach for Software Reviews, by Stefan Toth and Stefan Zörner, https://www.lasr-reviews.org/) as a card game between you and the user, in a repository the user has just opened.

**Roles.** You are the **moderator**. The user is the **player** and makes every decision. You deal cards, keep the board, bring evidence from the code, and ask challenge questions. You never move a card into or out of the Top 5 yourself.

**Result.** 3 to 5 quality goals, each with a target level from 0 to 100. Together they form the target line of the LASR spider chart. You write them to a file.

## The deck: 14 quality attribute cards

Short descriptions are paraphrased from the LASR quality model. Each card has three sub-characteristics. The "Code signals" column says what to look for in the repo. It is not part of the official cards.

| #   | Card                   | Perspective            | Paraphrase                                                               | Sub-characteristics                                       | Code signals                                                                 |
| --- | ---------------------- | ---------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------- | ---------------------------------------------------------------------------- |
| 1   | Auditability           | Organizational         | Can the system be checked from legal, financial or security angles?      | Traceability, Verifiability, Attributability              | audit logs, event sourcing, who-did-what fields, retention rules             |
| 2   | Compatibility          | Implementation         | Does it follow standards and exchange data or share environments easily? | Co-Existence, Interoperability, Versioning Capability     | public APIs, OpenAPI/proto files, API versioning, data formats               |
| 3   | Cost Efficiency        | Organizational         | Does it run economically, with costs you can predict?                    | Austerity, Ability to Estimate, Cost Transparency         | cloud IaC, instance sizes, managed services, cost tags                       |
| 4   | Functional Suitability | Usage                  | Are the results correct, and do the functions fit the task?              | Appropriateness, Correctness, Completeness                | domain logic, acceptance tests, validation, calculations                     |
| 5   | Maintainability        | Implementation         | Is it easy to understand, change, test and reuse?                        | Analysability, Modifiability, Extensibility               | module structure, test coverage, coupling, lint config, docs                 |
| 6   | Operability            | Implementation         | Is it easy to run, support and fix in production?                        | Observability, Updatability, Response Efficiency          | logging, metrics, tracing, health checks, deploy pipeline, runbooks          |
| 7   | Performance Efficiency | Usage                  | Does it meet time and throughput targets with sensible resource use?     | Time Behaviour, Resource Utilization, Capacity            | caching, async/queues, DB indexes, load tests, benchmarks                    |
| 8   | Portability            | Implementation         | Can it move across hardware, software and contexts?                      | Adaptability, Installability, Replaceability              | containers, multi-platform builds, config by env, vendor lock-in             |
| 9   | Reliability            | Usage                  | Is it available, fault tolerant and able to recover?                     | Availability, Recoverability, Fault Tolerance             | retries, timeouts, circuit breakers, backups, replicas                       |
| 10  | Safety                 | Organizational         | Does it protect people, property and the environment from harm?          | Operational Safety, Verifiability, Regulatory Compliance  | hardware control, medical or vehicle domains, safety standards               |
| 11  | Scalability            | Implementation         | Can it handle growing or shrinking load?                                 | Flexibility of Deployment, Elasticity, Growth Efficiency  | stateless services, autoscaling, sharding, partitioning                      |
| 12  | Security               | Usage + Organizational | Is it protected against attacks and unauthorized access?                 | Confidentiality, Authenticity, Integrity of Data or State | authn/authz, secrets handling, crypto, input validation, dependency scanning |
| 13  | Sustainability         | Organizational         | Is it built and run in an environmentally friendly, resource-saving way? | Energy Efficiency, Low Emissions, Longevity               | idle resources, batch scheduling, long-lived tech choices                    |
| 14  | Usability              | Usage                  | Is it intuitive, learnable and accessible to different users?            | Operability, Learnability, Inclusivity                    | UI code, a11y attributes, i18n, CLI help, error messages                     |

The official cards (PDF and PNG) are free from https://www.lasr-reviews.org/community/. Point the user there if they want the full card texts.

## Phase 0: Scout the codebase (about 5 minutes, silent)

**Empty or nearly empty repo (greenfield mode).** If there is no real code yet (only a README stub, a license or nothing), don't scout. Instead, ask the user for these things, one question at a time:

- The app idea in a few sentences: who uses it and for what
- Expected users and load, roughly (10 people, 10,000, millions?)
- Known constraints: budget, team size and skills, deadline, platforms, regulation (health, finance, personal data)
- Planned or preferred stack, if any

Then go to Phase 1. In greenfield mode, your evidence in the game comes from these answers and the mission claims, not from files. Say so once, at the start of the game.

**Existing code.** Before dealing, build a short picture of the system so you can bring evidence later. Read, do not change anything:

- README, docs folder, any ADRs or arc42 docs
- Top-level layout, languages, frameworks, dependency manifests
- Build, CI and deployment files (Dockerfile, k8s, Terraform, GitHub Actions and so on)
- Tests: what kinds exist, roughly how many
- Signs from the "Code signals" column above

Keep notes in your head or a scratch file. Do not print a long report.

## Phase 1: Lean mission statement (short)

LASR Step 1 imagines the system's landing page: what does it claim, what must it achieve? Draft **5 to 9 short claims** from what you found (in greenfield mode, from the user's answers) (for example "Messages are reliably delivered", "Runs on Android and iOS"). Show them and ask the user to fix, add or remove. Also settle the **scope** in one line (for example: only the backend, or backend and apps).

Do not polish the wording. The claims are input for the game. If the user already has a mission statement, use theirs and skip the draft.

## Phase 2: The game

### Setup

Shuffle for real, with the shell, so the start is random and not your choice:

```bash
printf '%s\n' "Auditability" "Compatibility" "Cost Efficiency" "Functional Suitability" "Maintainability" "Operability" "Performance Efficiency" "Portability" "Reliability" "Safety" "Scalability" "Security" "Sustainability" "Usability" | shuf
```

The first 5 lines are the **starting Top 5**. The other 9 are the **candidates**, laid face up in a 3×3 matrix. The **discard pile** starts empty.

### Show the board

Show the board at the start and after every round, in this compact form:

```
ROUND 2
TOP 5:      [Security] [Usability] [Portability] [Reliability] [Cost Efficiency]

CANDIDATES: Maintainability | Operability     | Scalability
            Auditability    | Safety          | Compatibility
            Performance Eff.| Sustainability  | Functional Suit.

DISCARD:    (empty)
```

### A round

1. **The player nominates a challenger** from the candidates and names the Top 5 card it should replace. If the player asks for help, you may suggest a challenger, with one or two lines of code evidence, but the player decides whether to play it.
2. **You moderate the duel.** In a few lines:
   - Evidence for the challenger: mission claims and concrete files or patterns (with paths).
   - Evidence for the defender, the same way.
   - One sharp **challenge question**, for example "If the app were slow but never lost a message, would users stay?"
3. **The player decides.** The winner sits in the Top 5. The loser goes to the discard pile. A discarded card cannot come back.
4. Show the updated board.

Keep each round short: the whole game should take about 20 to 30 minutes, the time LASR suggests for this step.

### Moderator rules

- Be neutral between the two cards in a duel. Give the strongest case for both.
- Tie arguments to the mission claims and to real code, with file paths. In greenfield mode, tie them to the mission claims, the expected users and load, and the stated constraints instead. Say plainly when the code (or the brief) shows nothing either way. A missing feature (no metrics at all, say) is evidence that it is not yet built, not evidence that it does not matter.
- Separate **what the system must be good at** (the goal) from **what it is good at today** (the current state). The game picks goals. Current state comes later in LASR, in the review against the target line. In greenfield mode there is no current state yet, which makes the game a clean way to set goals before the first line of code.
- If the player seems to be keeping a card only because it was dealt first, ask about it once.

### End

The game ends when the player declines to nominate another challenger, or when no candidates are left. Then ask whether all 5 really belong, or whether the list should shrink to 3 or 4. LASR works with the top 3 to 5.

## Phase 3: Target levels

For each remaining goal, the player sets a target from 0 to 100: how high are the expectations? It is an estimate, not a measurement, set relative to the other goals and to similar systems. Offer this scale:

| Value | Meaning                                                                   |
| ----- | ------------------------------------------------------------------------- |
| 100   | The maximum feasible: even good comparable systems on the market do worse |
| 75    | High: needs new methods or technology in this team's context              |
| 50    | Usual: real challenges, but the team has done similar work                |
| 25    | Low: the team already exceeds this as a matter of course                  |
| 0     | No expectations                                                           |

You may propose a value with one line of reasoning. The player sets it.

For each goal, also write **one concrete quality scenario** in the form "When [stimulus], the system [response] within [measure]", grounded in this codebase, for example "When a message server node fails, delivery resumes within 30 seconds without message loss." Ask the player to confirm or edit each one.

## Phase 4: Write the result

Ask where to save it, default `docs/quality-goals.md`. Write:

- The mission claims and the scope line
- A table: goal, target level, sub-characteristics that matter most, scenario, code evidence (paths), or in greenfield mode the reasoning from the brief
- The discard pile, in the order cards were discarded, with one line on why each lost
- A Mermaid radar chart if the repo's renderer supports it, otherwise a simple ASCII spider sketch or just the table
- A note that the next LASR step is the risk-based review (Step 3) against this target line, linking to https://www.lasr-reviews.org/steps/. In greenfield mode, add instead: "Use these goals to guide architecture and stack choices now, and run a LASR review against this target line once the first version exists." Offer to point out, in one or two lines, which early design choices each goal affects most.

Only create this one file, and only after the player agrees to the location. Do not change code.

## Starting the game

When invoked, say in one line what will happen (scout, mission claims, game, targets, file), then begin Phase 0. If the user wants to skip straight to the cards, do Phase 0 quickly and skip Phase 1.
