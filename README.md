<h1 align="center">decision-pipeline</h1>

<p align="center">
  <b>Let models estimate. Let code decide. Let people correct it later.</b><br>
  A small TypeScript core for LLM features you can trace, tune and trust.
</p>

<p align="center">
  <a href="https://github.com/dipseth/decision-pipeline/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/dipseth/decision-pipeline/ci.yml?branch=main&style=flat-square&label=tests" alt="tests"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-5F9D8A?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript strict">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/runtime%20deps-zod%20only-9C8A45?style=flat-square" alt="Runtime dependencies: zod only">
</p>

<p align="center">
  <img src="assets/your-logic-here.jpg" height="260" alt="A cartoon geisha holds up a postcard reading 'YOUR LOGIC HERE'">
  &nbsp;
  <img src="assets/welcome-to-doom.jpg" height="260" alt="The same postcard: 'Welcome to you're DOOM!'">
</p>

---

Most LLM features start life as a chain: ask a model, trust its answer, save it. That is hard to debug, hard to tune, and every request pays for the biggest model.

A **decision pipeline** is a small, declared graph that works differently:

- 🎲 **Models estimate.** A `decide` node asks a model for *probabilities* ("how likely is this a refund request?"), never for the answer itself. We use [Jev](#jev-llms-and-code-who-does-what), a calibrated evaluator built for exactly this.
- 🚦 **Code decides.** A **gate** is plain code that turns those probabilities into a branch, using thresholds you can tune. Every threshold it used is recorded.
- 💸 **The big model is the fallback.** A generative model runs only on the branch that needs it. When the cheap path is confident, nothing is generated at all.
- 👍 **People close the loop.** Every pipeline declares where a human signal lands (a 👍, a rating, a correction). It lands on an *earlier* node and improves the next run. No run ever waits for a person.
- 🧾 **Every run leaves one record.** One trace, one cost total, the route taken, and every probability and threshold. That is enough to replay the run, score it, or train on it.
- 🧪 **Changes are tested before they ship.** Run a challenger beside the live pipeline and get a pre-registered verdict: *supported*, *refuted* or *inconclusive*.

This repo is the core: the manifest, the contract check, the runtime, and the experiment tooling. Its only runtime dependency is [`zod`](https://zod.dev). Your models, database and tracer plug in as **ports**, so the core runs anywhere and its tests need no network.

## What one looks like

A support-ticket triage pipeline. A model estimates whether a ticket is a refund request. If it is sure, a canned reply goes out and no text is generated. If not, a writer model drafts a reply and a check validates it.

```mermaid
flowchart LR
  ticket([ticket]) --> classify["<b>classify</b><br/>decide · P(refund)"]
  classify --> gate{"<b>gate</b><br/>P ≥ 0.8 ?"}
  gate -- canned --> canned["<b>canned</b><br/>code · fixed reply"]
  gate -- writer --> writer["<b>writer</b><br/>generate · LLM drafts"]
  writer --> check["<b>check</b><br/>code · validate"]
  canned --> save[("<b>save</b><br/>store")]
  check --> save
  save --> reader([customer reads the reply])
  reader -. "👍 / 👎 lands on the gate" .-> gate

  classDef decide fill:#dbeafe,stroke:#2563eb,color:#0b1b3a
  classDef gate fill:#fef3c7,stroke:#d97706,color:#3a2604
  classDef code fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef generate fill:#ede9fe,stroke:#7c3aed,color:#1e1037
  classDef store fill:#dcfce7,stroke:#16a34a,color:#052e12
  class classify decide
  class gate gate
  class canned,check code
  class writer generate
  class save store
```

<sub>Blue: a model estimates · Amber: code decides · Purple: a model writes · Green: saved · Dotted: a human signal, landing on a later run.</sub>

## Draw any pipeline

The same graph a manifest declares can be drawn from its JSON, with no dependencies:

```ts
import { renderPipelineSvg } from "@rivers/decision-pipeline";

const svg = renderPipelineSvg(pipeline.toJSON(), { title: "Scale" });
// one SVG string — write it to a file (`standalone: true` embeds light/dark),
// or inline it in a page, where text is `currentColor` and the tints are
// `--dp-*` custom properties. Every node, edge, branch and feedback edge
// carries a data-* attribute, so a run view can light up the path it took.
```

Two pipelines from production, drawn this way. Left, **Scale**: a fast classifier, code arithmetic, and a writer model only when the wording has to change; the cook's rating and any flagged line come back to the gate and the classifier. Right, **Cuisine tagging**: one gate with four branches, a probe writer feeding a second decide node, and three feedback edges of different forms (a score, a feature, a review queue) from one chip.

<p align="center">
  <img src="assets/pipeline-scale.svg" alt="The Scale pipeline: classify → table → gate ⑂ direct | writer → agent ⑂ quick | full → guard → changes → persist, with the scaling-notes surface feeding back" width="46%">
  &nbsp;
  <img src="assets/pipeline-cuisine.svg" alt="The cuisine pipeline: taxonomy → decide → evidence → route ⑂ jev_leaf | jev_only | tail | gemini_flat → persist, with the cuisine-chip surface feeding back three ways" width="52%">
</p>

Read it top to bottom: every edge out of a node leaves by one trunk, every edge in arrives by one drop, and an edge that skips layers runs down a rail at the left with a tap into each layer it feeds — a node feeding six others is one line. The branch that reaches a node sits on its doorstep. The human surface is below the run; its dashed rail at the right climbs back to the node the signal lands on.

## Explain any pipeline

The same JSON can be explained in plain words, for a reader on a scale — a five-year-old, a ten-year-old, a fifteen-year-old, an engineer. The package builds the brief and the prompt; you bring the model:

```ts
import { explainPipeline, explainCacheKey } from "@rivers/decision-pipeline";

const json = pipeline.toJSON();
const key = explainCacheKey(json, { level: "eli10", language: "es" });
// "scale:4f1c…:eli10:es" — pipeline · version · level · language

const { text } = await explainPipeline(json, { level: "eli10", title: "Scale", languageName: "Spanish" },
  async ({ system, user }) => (await myModel.generate({ system, prompt: user })).text);
```

`explainVersion(json)` hashes what the pipeline *does* — nodes, gates, thresholds, edges, feedback — and ignores timeouts, cache policy and eval settings, so an explanation is cached per version of the pipeline and written at most once per level and language. `explainBrief(json)` is the manifest written out for a model, the same at every level; the level changes only the instructions. `EXPLAIN_SYSTEM_PROMPT` is the default system half, for a host that manages its prompts elsewhere.

## Quick start

Not on npm yet. Install it from GitHub:

```bash
npm install github:dipseth/decision-pipeline zod
```

The package ships TypeScript source, so use it from a toolchain that compiles TypeScript: `tsx`, Vite, Bun, or Next.js with `transpilePackages`.

This is the pipeline in the diagram:

```ts
import { z } from "zod";
import { definePipeline, runPipeline } from "@rivers/decision-pipeline";
import { testPorts } from "@rivers/decision-pipeline/testing";

const Ticket = z.object({ id: z.string(), text: z.string() });
const Reply = z.object({ text: z.string() });

export const triage = definePipeline({
  id: "triage",
  fact: "reply",                       // the one thing this pipeline produces
  input: Ticket,
  output: Reply,
  trigger: ["on-demand"],
  group: (t) => `ticket-${t.id}`,      // groups related runs in your tracer
  result: ["canned", "check"],         // whichever of these ran is the answer

  nodes: {
    // A model gives probabilities, never the answer.
    classify: { kind: "decide", questions: "is-refund-request", version: "1" },

    // Code makes the call. Thresholds are data, so they can be tuned and recorded.
    gate: {
      kind: "code", role: "gate", branches: ["canned", "writer"],
      thresholds: { sure: 0.8 },
      run: ({ primary, thresholds }) => {
        const p = (primary as Record<string, number[]>).refund?.[0] ?? 0;
        return p >= thresholds.sure!
          ? { branch: "canned", confidence: p }
          : { branch: "writer", reason: "not sure it's a refund", confidence: p };
      },
      version: "1",
    },

    // The cheap path: no generative model at all.
    canned: { kind: "code", role: "derive", run: () => ({ text: "Your refund is on its way." }), version: "1" },

    // The expensive path, only when the gate isn't sure.
    writer: { kind: "generate", prompt: "support-reply", route: "support-writer", version: "1" },
    check: { kind: "code", role: "validate", run: ({ primary }) => primary, onFailure: "revert", version: "1" },

    save: { kind: "store", target: "tickets-db", scope: "user", version: "1" },
  },

  edges: [
    { from: "classify", to: "gate" },
    { from: "gate", to: "canned", when: { gate: "gate", branch: "canned" } },
    { from: "gate", to: "writer", when: { gate: "gate", branch: "writer" } },
    { from: "writer", to: "check" },
    { from: "canned", to: "save" },
    { from: "check", to: "save" },
  ],

  // Where a human's 👍/👎 lands: on the gate, so its threshold can be re-tuned.
  feedback: [{
    id: "thumbs", from: "surface:reply", to: "gate",
    source: "explicit", scope: "user", form: "score", latency: "deferred",
    score: { name: "reply_helpful", dataType: "BOOLEAN" },
  }],

  eval: { dataset: "triage-eval", gateMetric: "score_positive" },
});
```

Run it with the in-memory ports from `/testing`, where a scripted "model" says 93% refund:

```ts
const ports = testPorts({
  decide: { classify: { distributions: { refund: [0.93, 0.07] } } },
});

const { output, route, record } = await runPipeline(
  triage, { id: "t-42", text: "I was charged twice, please refund" }, ports,
);

route;          // "canned": no generative model was called
output.text;    // "Your refund is on its way."
record.nodes;   // classify (with its distributions), gate (branch + thresholds),
                // canned, save, plus writer and check marked as skipped, with the reason
```

Script the model to say 41% instead, and the same pipeline takes the `writer` branch. The record then says why: `branch_reason: "not sure it's a refund"`. In production you pass real ports instead of `testPorts()`: see [Ports](#ports-bring-your-own-everything).

## Python

The same core is available as a Python package, [`decision-pipeline-python`](https://github.com/dipseth/decision-pipeline-python), with the same manifest contract, run record and JSON wire formats, so a spec written for one runs on the other, and the same hashes, versions and fingerprints. Not on PyPI yet:

```bash
pip install "decision-pipeline[jsonata] @ git+https://github.com/dipseth/decision-pipeline-python"
```

Its README has the quick start and the TypeScript → Python name map. The [`decision-pipeline` skill](.claude/skills/decision-pipeline/SKILL.md) in this repo covers both languages.

## The rules

A graph is a decision pipeline when it follows seven rules. `definePipeline` checks six of them when the manifest loads, and the runtime enforces the seventh. A broken manifest throws a `PipelineContractError` that lists **every** violation at once, not just the first.

| | Rule | Why |
|---|---|---|
| 1 | It produces **one named fact**, saved with the route that produced it | Any saved answer can be traced back to the branch, version and run behind it |
| 2 | At least one node is a **gate**, and a gate is **code** | A probability plus a threshold can be tuned and replayed. A model's "yes" can't |
| 3 | Every branch has a **cheap fallback** | Including "skip the generative step entirely" |
| 4 | At least one **feedback edge**, landing on an earlier node | Without a way for people to correct it, it's just a chain |
| 5 | Human review is **never inside a run** | Runs finish on their own. Review happens later, on a feedback edge |
| 6 | The pipeline's own answer stays **separate from human overrides** | Otherwise the gate could never be scored again |
| 7 | **One run is one trace** | One root span, one child span per node that ran |

## Five kinds of node

| Kind | What it does | Can branch? |
|---|---|---|
| `read` | Loads reference data the run needs | no |
| `decide` | Asks a model for **probabilities** over fixed questions | no |
| `generate` | Asks a model to **write**, optionally with tools | no |
| `code` | Transforms, validates or derives data, or acts as a **gate** | only `role: "gate"` |
| `store` | Saves the fact, at a declared scope | no |

Only a code gate can branch. That is the whole idea: models inform the decision, and code makes it.

A node that fails declares what happens next with `onFailure`: `fallback` (run a backup body), `skip`, `revert` (pass the input through unchanged, which suits a validator), or `fail` (the default). Every node carries a `version`. The run's version is a hash of every node version, prompt version, threshold value and experiment arm that resolved at run start, so a record always names the exact configuration that produced it.

## Jev, LLMs and code: who does what

The `decide` port accepts any model that returns probabilities. Ours is [Jev](https://docs.typesafe.ai) from TypeSafe, a calibrated evaluator. You send it one **state** (a JSON object) and many small **questions**, and it answers every question with a probability distribution in a single request. It never writes prose, which is exactly what a `decide` node wants.

Each of the three does the job it is best at:

| | Good at | In a pipeline |
|---|---|---|
| **Jev** | Calibrated snap judgments over a fixed state: yes/no, pick one of N, rate 1–5. Cheap (input tokens only) and fast, even with dozens of questions | `decide` nodes: classify, verify, rank |
| **An LLM** | Writing, reasoning over messy input, using tools | `generate` nodes, only on the branch that needs one, and the [probe writer](#probes-let-an-llm-write-jevs-questions) |
| **Code** | Arithmetic, counting, thresholds, anything that must be exact and replayable | gates, transforms, validators, and combining Jev's answers |

A decide port backed by Jev is short. The package ships the wire helpers (`jevAnswersToDecideResult`, `jevHeaders`, `checkJevRequest`), so the port is just the fetch:

```ts
import {
  JEV_ENDPOINT, JEV_MODEL, checkJevRequest, jevAnswersToDecideResult, jevHeaders,
  type DecidePort, type JevRequestBody,
} from "@rivers/decision-pipeline";

export const jevDecide: DecidePort = async (req) => {
  const probes = Object.fromEntries(
    Object.entries(req.probes).map(([slot, { why, ...question }]) => [slot, question]), // `why` is for humans only
  );
  const body: JevRequestBody = {
    model: JEV_MODEL,                                      // "jev-1.14.0"
    state: buildState(req.input),
    questions: { ...loadQuestions(req.questions), ...probes }, // your fixed set + this run's probes
  };
  const problems = checkJevRequest(body);                  // e.g. a Box sent to jev-1.13.0
  if (problems.length > 0) throw new Error(problems.join("; "));
  const res = await fetch(JEV_ENDPOINT, {
    method: "POST",
    headers: { "content-type": "application/json", ...jevHeaders(process.env.TYPESAFE_API_KEY!, body) },
    body: JSON.stringify(body),
  });
  const { answers, usage } = await res.json();
  // noul -> [p], choice/score -> one probability per option, box -> `boxes` (see below)
  return jevAnswersToDecideResult(answers, { usage, costUsd: (u) => (u.input_tokens ?? 0) * 0.042e-6 });
};
```

With the official [`@typesafe-ai/sdk`](https://docs.typesafe.ai/sdk/javascript) (Node 22+) the port is shorter: the client handles auth, retries, images as multipart and compression. Two things it does not do: send the danger-zone headers (`jevExtraHeaders` does, for the per-call `headers` option), and pin a model (its default is `jev-latest`; pass `JEV_MODEL`). The helpers read SDK objects (`image()`, `withAssets` text, `systemOne` results) by shape as well as plain JSON, and this package does not depend on the SDK.

```ts
import { TypeSafeClient } from "@typesafe-ai/sdk";
import { JEV_MODEL, checkJevRequest, jevExtraHeaders, jevResponseToDecideResult, type DecidePort } from "@rivers/decision-pipeline";

const client = new TypeSafeClient(); // reads TYPESAFE_API_KEY; reuse one client

export const jevDecide: DecidePort = async (req) => {
  const probes = Object.fromEntries(Object.entries(req.probes).map(([k, { why, ...q }]) => [k, q]));
  const state = buildState(req.input);                     // may hold image() anywhere
  const questions = { ...loadQuestions(req.questions), ...probes };
  const problems = checkJevRequest({ model: JEV_MODEL, questions });
  if (problems.length > 0) throw new Error(problems.join("; "));
  const res = await client.systemOne(
    { state, questions, model: JEV_MODEL },
    { signal: req.signal, headers: jevExtraHeaders({ state, questions }) }, // images header for a Box or an image
  );
  return jevResponseToDecideResult(res, { costUsd: (u) => (u.input_tokens ?? 0) * 0.042e-6 });
};
```

What we learned running Jev behind gates in production:

- **One state, many questions, one request.** Questions are answered independently of each other, so extra questions are nearly free. Never fan out N calls over the same material. Put everything in one state and point each question at its part with a backticked path: ``is `ingredients[3]` a leavening agent?``
- **Ask atomic questions and combine them in code.** "Is this the dish they want?" is several questions at once. Ask the literal facts separately (is the excluded ingredient present? does the technique match?) and weight them in a `code` node. Those per-question probabilities also make good training features.
- **Gate on confidence, and don't reuse thresholds across question types.** A yes/no (`noul`) probability is absolute, while a `choice` is relative to its options. The same question asked both ways gives different numbers, so tune each threshold against its own question.
- **Math, counting and dates go in code**, not in a question. So does filtering: send Jev only the part of the state the questions are about.
- **Pin the model version** (`jev-1.14.0`, not `jev-latest` or `jev-preview`) once thresholds are tuned. Aliases move, and a threshold tuned on one model version means something else on the next. `jev-latest` moves from 1.13.0 to 1.14.0 about a week after the 1.14 release (TypeSafe promises 60 days' notice before 1.13.0 is deprecated), so a pipeline on the alias changes model underneath its thresholds. Moving a live pipeline from 1.13 to 1.14 is a challenger like any other change: shadow it, then re-tune the gates on its records.

## Box: find where something is in an image

TypeSafe's October 2026 release puts three "danger zone" features behind per-request headers: **images**, which work on every Jev including `jev-1.13.0` (`TypeSafe-Danger-Zone-Images: true`; an image is an asset whose id can go anywhere in the JSON: state, instructions or criteria), **longer context** (`TypeSafe-Danger-Zone-Long-Context: true`), and a fourth question type, **Box**, on `jev-1.14.0` only. TypeSafe calls them dreamer-ready, not production-ready: format and accuracy may still change, and every model is weaker on images than on text, so decompose image questions as finely as you can. `jevHeaders` adds the images header when a request carries an image or a Box, and the long-context one only when you pass `{ longContext: true }` (keep state small anyway: send Jev only what the questions are about).

A Box ("the coffee mug in \`photo\`") is answered with the four edges of a box around the target, as fractions of the image (`left`/`right` of the width, `top`/`bottom` of the height, origin top-left), plus a `confidence`.

A Box is still an estimate, so it fits the pipeline without a new node kind:

- **The decide port returns it under `boxes`.** `jevAnswersToDecideResult` does this for you. The runtime checks each box (edges in 0..1, `left < right`, `top < bottom`; a bad one fails the node, so `onFailure` decides), records it on the node as `boxes`, and mirrors its confidence into `distributions` as `[confidence]` (option `"confidence"`). A gate thresholds a Box's confidence exactly as it does a Noul, and offline re-tuning works from records alone.
- **The edges reach code, not the gate's branch.** `interpret` gets them as a third argument, and every later node reads `args.boxes.<decideNode>.<question>` (`$boxes` in a JSON spec). The decide node's value keeps its shape, so adding a Box to a question set never breaks an existing gate expression.
- **There is no "not found".** A Box about something absent still returns four edges. Ask a Noul ("Is there a coffee mug in \`photo\`?") in the same request, and let the gate ignore the box when it is low.
- **Code does the geometry.** `boxToPixels` (PIL crop order), `padBox` (the docs' answer to a low-confidence box you must not cut off), `boxIoU` (score a person's redrawn box against the pipeline's, a natural `score` feedback edge), `tileBoxes` + `boxFromTile` (find a small target: a Choice over tiles, then a Box on the tile's crop, mapped back), and `edgeCheckQuestions` + `expandBoxEdges` (one Noul per edge on the crop, the check that caught 30 of 36 cut-off crops in TypeSafe's test).
- **The record gains flat features**: `<node>.<question>.box_area`, `.box_cx`, `.box_cy` beside the usual `.top` (the confidence).

```ts
locate: {
  kind: "decide", questions: "jev-mug-locate", state: ["photo"], version: "1",
  // jev-mug-locate = { mug_visible: noul "Is there a coffee mug in `photo`?", mug: box "the coffee mug in `photo`" }
},
gate: {
  kind: "code", role: "gate", version: "1",
  branches: ["crop", "pad_crop", "none"],
  thresholds: { visible: 0.5, box: 0.6 },             // no recommended Box threshold yet: tune on your images
  run: ({ primary, thresholds: t }) => {
    const d = primary as Record<string, number[]>;    // the Box's confidence is d.mug[0]
    if (d.mug_visible[0] < t.visible) return { branch: "none", reason: "no mug" };
    return d.mug[0] >= t.box ? "crop" : "pad_crop";
  },
},
pad_crop: {
  kind: "code", role: "derive", version: "1", thresholds: { pad: 0.05 },
  run: ({ boxes, input, thresholds }) =>
    boxToPixels(padBox(boxes.locate.mug.box, thresholds.pad), input.width, input.height),
},
```

Probes stay Noul, Choice and Score: a probe is evidence for a writer, and a box for an input-specific target is better asked as a fixed question so its confidence can be tuned.

## Probes: let an LLM write Jev's questions

A `decide` node's `questions` are fixed: the same set on every run. That is what makes a gate tunable, but a fixed set can't ask about the one odd thing in *this* input: a recipe that calls itself Thai but uses capers and cream, or a support ticket that mentions two orders.

**Probes** fill that gap. An upstream `generate` node, the **probe writer**, looks at the same state Jev will see and writes a few questions about what is ambiguous or easy to get wrong. The runtime validates them, Jev answers them in the same request as the fixed questions, and a later writer reads the answers as evidence.

```mermaid
sequenceDiagram
  autonumber
  participant R as runtime
  participant W as probe writer (LLM)
  participant J as Jev
  participant T as writer (LLM)
  R->>W: the state + the goal + what's already settled
  W-->>R: up to N questions, each pointing at a state path
  Note over R: validate: schema, cap, duplicates,<br/>length, a real state path.<br/>Drops are recorded with a reason
  R->>J: ONE request: the state + fixed questions + probes
  J-->>R: a probability per question
  Note over R: gates see the fixed answers only
  R->>T: the input + the probe answers, as evidence
  T-->>R: the fact
```

Declaring it is two nodes and an edge:

```ts
probe_gen: { kind: "generate", prompt: "jev-probe-writer", route: "probe-writer", onFailure: "skip", version: "1" },
probe:     { kind: "decide", probes: { from: "probe_gen", max: 4, paths: ["recipe"] }, onFailure: "skip", version: "1" },
// edges: probe_gen → probe → the writer that reads the answers
```

The probe writer returns plain JSON, one entry per question, in Jev's own question types:

```json
[
  { "type": "noul", "instructions": "Does `recipe.ingredients` include capers?", "why": "capers point away from Thai" },
  { "type": "choice", "instructions": "How is the custard in `recipe.steps` thickened?",
    "criteria": { "egg_yolks": "yolks, tempered", "starch": "flour or cornstarch", "neither": "neither" } }
]
```

The guarantees that make this safe:

| Guarantee | How |
|---|---|
| A bad probe never reaches Jev | schema, a hard cap (8), duplicates, length, at most 12 choice options, and every probe must name a backticked state path from `paths`. Every drop is recorded with a reason |
| Probes never tune a gate | gate bodies see `args.probes = {}` and `interpret` sees fixed questions only, so a threshold is only ever tuned against questions that exist on every run |
| Replayable | the probe **text** is on the run record (`nodes[].probes.asked`), because no prompt version could recover it |
| Bounded features | only aggregates are recorded as features (`<node>.probes.{asked,answered,dropped,min_margin,max_entropy,mean_entropy}`), since `probe_0` means something different on every run |
| `why` stays private | the writer's reason for each probe is kept for the human reading the trace and never sent to Jev |

Two lessons from production:

- **Never let the writer re-ask the decision.** Our first probe-writer prompt produced about one mini re-classification per recipe: a `choice` whose options included the answer Jev had already ranked first. Jev agreed with itself, the writer downstream read that as corroboration, and confidence inflated. The prompt now forbids asking the decision "in any wording or as a choice among its candidate answers" and asks for observable facts instead: is X present, is technique Y used, does Z say W. The good probes were facts like capers vs chiles (1.0) or a separating-custard technique (0.96).
- **Probes have to earn their cost, like any change.** We ran a locked [trial](#improving-a-pipeline-safely) on cuisine classification: the same pipeline with probes on and off, 180 held-out recipes, graded by a blind judge. Accuracy was identical (difference 0.000, interval [−0.027, 0.027]), and probes cost 27% more, so cuisine runs without them. Probes stay in pipelines where they add evidence, such as verifying a rewritten recipe line by line.

## What you see in Langfuse

The core imports no tracing vendor. Our host binds the `tracer`, `scores`, `queue` and `dataset` ports to [Langfuse](https://langfuse.com), and one run becomes one trace. This is a cuisine run that took the `tail` branch, with probes on:

```
pipeline:cuisine                        trace · session "cuisine-<recipeId>" · tags: tail, route:tail
│   metadata: cuisine_route=tail · cuisine_version=<hash> · cuisine_run_id · run_key · cost_usd
│             skipped=[jev_leaf, jev_only, gemini_flat]
│   output:   the fact itself (the cuisine), not runtime bookkeeping
├── taxonomy       span · read
├── decide         span · decide ─ the batched Jev ranking call, in its own trace, cost split pro rata
├── evidence       span · code
├── route          span · gate  ─ branch=tail · branch_reason · thresholds={…}
├── probe_gen      span · generate
│   └── cuisine-probe-writer    generation · prompt "jev-probe-writer" vN · output: the probes
├── probe          span · decide ─ probes_asked=3 · probes_dropped=0
│   └── cuisine-probe           generation · Jev · input: state + probe_0…probe_2 · output: the answers
├── tail           span · generate ─ reads the probe answers as evidence
└── persist        span · store
scores:  a 👍/👎 or a correction lands here, on this trace
```

Every node span carries `step_id`, `kind`, `node_version`, `input_hash` and `cost_usd`, plus `branch` and `thresholds` on a gate and `cache: "hit"` when a node's result came from the cache. Skipped branches have no span; they are listed on the root with their reason, so a trace reader never has to guess why a node is missing. The Jev calls are Langfuse **generations**, so the state, every question and every distribution are one click away, and the question set's prompt version is linked.

That gives a hand reader three ways in: filter by **tag** (`route:tail`, `shadow`, `arm:<experiment>=<arm>`), open a **session** to see every run for one item, or start from a **score** and walk back to the branch and thresholds that produced the answer.

### Tags: finding one sort of run

Langfuse filters cheaply on tags and not on metadata, so anything you want to find at a glance has to be a tag. The runtime derives `pipeline:<id>`, `fact:<fact>`, `route:<route>` (and each route segment on its own), `arm:<experiment>=<arm>` and `shadow`. Everything else you declare, in whichever place knows it:

| Who knows it | Where it goes | Example |
|---|---|---|
| The input | the manifest's `tags: (input) => [...]`; in a JSON spec, `"tags": ["kind:{kind}"]` | `kind:refund`, `reach:shared` |
| The gate, once it has decided | `tags` on the verdict: `return { branch, reason, tags: [...] }`; on a JSON rule, `"tags": [...]` | `why:thin-precedent`, `asked-person` |
| A model port | `tags` on a `DecideResult` or `GenerateResult` | `judge:fallback`, `prompt-override` |
| Only the host | `runPipeline(..., { tags })` | `prod`, a tenant |

```ts
const surface = definePipeline({
  // ...
  tags: (d) => [`kind:${d.kind}`, d.source === "ask" ? "asked-person" : "decided-alone"],
  nodes: {
    gate: {
      kind: "code", role: "gate", branches: ["ask", "tell"], thresholds: { min_n: 5 }, version: "1",
      run: ({ primary, thresholds }) =>
        primary.n < thresholds.min_n
          ? { branch: "ask", reason: `only ${primary.n} like it`, tags: ["why:thin-precedent"] }
          : { branch: "tell", tags: ["why:record"] },
    },
  },
});
```

All four land on the root trace, cleaned (trimmed, no blanks, no repeats); a gate's tags are also kept on its own span's metadata, beside the branch that earned them. In a JSON spec a tag whose `{placeholder}` has no value is dropped, so an optional field never leaves a bare `reach:` behind. Tags are for the reader: they never enter a version hash (a rule's `tags` are left out of the node's body hash), and a `tags(input)` that throws costs the run its tags, never the run. Keep them to short `key:value` slugs with few distinct values; an id or free text belongs in metadata or the session.

## Ports: bring your own everything

The core imports no model SDK, database or tracing vendor. Every side effect goes through a **port** that you supply:

| Port | You provide | In-memory version in `/testing` |
|---|---|---|
| `decide` | A model that returns probabilities per question | `scriptedDecide` |
| `generate` | A model that writes, with tools | `scriptedGenerate` |
| `store` | Where the fact is saved | `collectingStore` |
| `tracer` | Spans. Its root trace id becomes the run id | `recordingTracer` |
| `prompts` | Prompt versions and configs | `staticPrompts` |
| `thresholds` | Runtime overrides for thresholds (env, remote config) | via `testPorts({ env })` |
| `scope` | Who is asking (user, tenant…) and what they may do | `staticScope` |
| `toolRegistry` | Which tools exist, and the permission each needs | `staticRegistry` |
| `cache` | Skip a node whose input was already seen | `memoryCache` |
| `scores` · `queue` · `dataset` | Where feedback, review items and eval runs go | `collectingScores` · `collectingQueue` · `collectingDataset` |
| `observers` | Anything that only *watches*: a record sink, a cost meter | `collectingObserver` |

The rule for adding a side effect: **a port returns something the run uses, and an observer only watches.** An observer that throws is logged and skipped, so it can never fail a run.

## Improving a pipeline safely

A live pipeline is the **champion**. Any change, whether a new threshold, a new node or a different model, is a **challenger**, and it earns its place with evidence.

```mermaid
flowchart LR
  goal(["a goal in plain words"]) --> propose["<b>propose</b><br/>a model writes the change<br/>as a JSON spec, the compiler<br/>checks it until it's valid"]
  propose --> shadow["<b>shadow</b><br/>the challenger runs beside<br/>the champion on real inputs,<br/>and never writes"]
  claim(["<b>claim</b><br/>“same answer on ≥ 90%,<br/>no extra cost”<br/>locked before any data"]) --> trial
  shadow --> trial["<b>trial</b><br/>paired rows on a<br/>held-out split"]
  trial --> verdict{"<b>verdict</b>"}
  verdict -- supported --> ship([ship the challenger])
  verdict -- inconclusive --> more([collect more rows])
  verdict -- refuted --> drop([keep the champion])

  classDef step fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef gate fill:#fef3c7,stroke:#d97706,color:#3a2604
  classDef good fill:#dcfce7,stroke:#16a34a,color:#052e12
  classDef bad fill:#fee2e2,stroke:#dc2626,color:#3b0808
  class propose,shadow,trial step
  class verdict gate
  class ship good
  class drop bad
```

1. **Propose.** `proposePipelineSpec` asks a model (your port) for a changed pipeline as JSON. The compiler returns every problem at once, and the model repairs the spec until it compiles and passes the rules.
2. **Shadow.** `runShadow` runs the challenger next to the champion. The champion ships exactly as it would alone. The challenger's writes are captured, never stored, and if it crashes the champion never notices. Model calls that both sides make identically are shared, so you measure the pipeline rather than model noise, and you pay only for the calls that differ.
3. **Claim.** A hypothesis is JSON: a metric, a test ("greater than 0.9"), optional guardrails (cost, latency) and a held-out split. `lockHypothesis` hashes it before any data arrives.
4. **Trial.** `collectTrial` gathers paired champion/challenger rows on the held-out side. `judgeTrial` returns *supported* only when the whole confidence interval clears the claim, *refuted* when the whole interval misses it, and *inconclusive* otherwise.

### Discover: let the errors write the next questions

`propose` changes a pipeline's shape. `discoverForSpec` changes what it asks. It follows TypeSafe's [autoresearch feature discovery](https://docs.typesafe.ai/cookbooks/autoresearch_feature_discovery) cookbook:

1. An LLM (your `author` port) proposes questions to add, revise or drop.
2. Jev (your `answer` port) answers them for every labelled row.
3. A small model learns from the answers.
4. Its worst-predicted rows go back to the author for the next round.

An add stays unless its answers barely vary. A revise or drop has to lower the cross-validated error, and checking one costs a refit, not a model call.

Discovery is **not a node**. A node runs once per input. Discovery runs over many recorded runs and their labels, and what it produces has to clear a shadow and a trial like any other challenger. It returns a patched spec that uses only kinds you already have:

| Node | Kind | What it does |
|---|---|---|
| `<prefix>_ask` | `decide` | Asks the discovered questions. Publish `questionSet` under its `questions` name. |
| `<prefix>_score` | `code` (`derive`) | The fitted model, written out as one JSONata `expr`. A refit is a new expression, so it is a new node version. |
| `<prefix>_gate` | `code` (`gate`) | Optional. `score >= $t.cut` picks a branch. The cut is a threshold like any other. |

The learner is linear on purpose: logistic regression for a yes/no target, ridge for a number. A model that has to live in a spec as one reviewable expression can't be a boosted forest. `attachLearnedGate` is the pure half, if you already have a model and only need the patch.

**Does linear cost accuracy?** Not on the cookbook's own data. We re-ran it ([examples/wine](examples/wine)) with the same 2,000 wine reviews and seeded 1,200/800 split, the same brief and the same author model (Sonnet 5), with Jev 1.13 answering and ridge in place of CatBoost. All numbers are RMSE on the 800 held-out reviews, in critic points:

| How the note becomes a score | Cookbook (CatBoost) | Here (ridge) |
|---|---|---|
| Predict the average | 3.09 | 3.09 |
| Ask Jev for the score outright, then rescale | 2.15 | 1.98 |
| Round 1 questions only | 1.87 | 1.80 (18 questions) |
| After 5 rounds | 1.77 (38 questions) | **1.73** (32 questions) |

Rounds 2–5 improved on round 1 by 0.070 points (95% CI [−0.125, −0.018]). The loop took 2.8 minutes, and the whole run cost well under $1 of Jev.

The patched spec then ran as a real pipeline, with its decide port calling Jev. Its scores matched the offline model to 1e-8 on every held-out note checked. One rule makes that true: **publish the wording the loop asked.** Build the answer port's questions with `learnedQuestionSet`, and pass the same `presence` criteria to the attach. Our first run skipped that. Its production scores drifted by up to 0.05 points and one of 25 routes flipped.

## In production

These pipelines run in production at [weReci](https://wereci.xyz), a recipe app. Scaling a recipe, classifying its cuisine, rewriting its steps, and curating its home shelf all run as decision pipelines. This is the recipe scaler:

```mermaid
flowchart LR
  req(["scale a recipe ×2"]) --> classify["<b>classify</b><br/>decide · is each ingredient<br/>linear or structural?"]
  classify --> table["<b>table</b><br/>code · scaling table"]
  table --> gate{"<b>gate</b><br/>every line confident,<br/>no notes, no swaps?"}
  gate -- direct --> direct["<b>direct</b><br/>code · scale it<br/>arithmetically"]
  gate -- writer --> agent{"<b>agent</b><br/>mild factor?"}
  agent -- quick --> quick["<b>writer_quick</b><br/>generate · 2 tools"]
  agent -- full --> full["<b>writer_full</b><br/>generate · 4 tools"]
  quick --> guard["<b>guard</b><br/>code · no line dropped"]
  full --> guard
  direct --> changes["<b>changes</b><br/>code · what changed, and why"]
  guard --> changes
  changes --> persist[("<b>persist</b>")]
  persist --> cook([the cook])
  cook -. "rating" .-> gate
  cook -. "flags a line → review" .-> classify

  classDef decide fill:#dbeafe,stroke:#2563eb,color:#0b1b3a
  classDef gate fill:#fef3c7,stroke:#d97706,color:#3a2604
  classDef code fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef generate fill:#ede9fe,stroke:#7c3aed,color:#1e1037
  classDef store fill:#dcfce7,stroke:#16a34a,color:#052e12
  class classify decide
  class gate,agent gate
  class table,direct,guard,changes code
  class quick,full generate
  class persist store
```

When the model is confident about every ingredient, code scales the recipe directly and no writer runs. Two gates share the rest: the first decides *whether* a model writes, and the second decides *which* one. Each writer gets only the tools its job needs. A cook's rating lands on the first gate, and a flagged line goes to a review lane that feeds the classifier.

## Reference

<details>
<summary><b>Everything the contract check enforces</b></summary>
<br>

| Rule | Check at load |
|---|---|
| One named fact | `fact` and `result` are required; `result` may not name the store node |
| A code gate | at least one `code` node with `role: "gate"`; only a gate may appear in `when.gate` |
| A fallback per branch | every declared branch has an outbound edge |
| A feedback edge | at least one, landing on a node that exists |
| Review is never in the run | structural: there is no `review` node kind |
| Separability | `overridable` requires a `store` node |

Plus: the graph is acyclic. `override` and `feature` feedback is only allowed at narrow scopes (`associated` or narrower). `derived` and `queue` feedback needs a review lane (`promoteVia`). `eval.gateMetric` must be a registered metric. `tools.allow` is a hard ceiling, and `tools.selectable.from` must be an upstream `decide` node. An experiment's assignment unit may not be narrower than the widest scope a feedback edge writes to. Named inputs must reference a node with an edge into this one.
</details>

<details>
<summary><b>Named inputs</b></summary>
<br>

A node can declare what it reads instead of digging through its inbound payloads:

```ts
leaf: {
  kind: "code", role: "derive",
  inputs: { row: "route.row", iteration: "$input.iteration" },
  run: (a) => pickLeaf(a.in.row, a.in.iteration),
  version: "1",
},
```

A ref is `<node>.<path>` or `$input.<path>`. Alternatives are separated by `|`, and a JSON literal can come last as a default (`decide.row | null`). Bodies read `args.in`, and ports get `request.in`. A renamed node breaks a binding **at load**, not silently at runtime.
</details>

<details>
<summary><b>Pipelines as data (JSON specs)</b></summary>
<br>

`compilePipelineSpec(json, registry, engine)` compiles a JSON spec into the same manifest `definePipeline` builds, so every rule still applies. Code nodes become data:

- `call`: a registered primitive (`id@version`) whose args are checked by its zod schema
- `rules`: a gate as ordered `{ when, branch, reason, confidence }`, with a catch-all last
- `expr`: a pure expression
- `assert`: a validation
- `inputs` alone: the node's output is its bindings

Expressions run through an injected engine. `@rivers/decision-pipeline/jsonata` is a [JSONata](https://jsonata.org) engine with a per-evaluation timeout; bring `jsonata` yourself.

The compiler never throws. It returns `{ pipeline, problems }` with every problem at once (shape, unknown primitives, expression syntax, a name that doesn't flow into its node, then the full contract), and that list is what a model's repair loop reads. A compiled node's version includes a hash of its body, so an edited expression is a new version. `describeRegistry(registry)` and `pipelineSpecJsonSchema()` are what a model reads to write a spec.
</details>

<details>
<summary><b>Experiments are patches</b></summary>
<br>

An experiment arm is a `ManifestPatch` over the *declarative* half of a manifest: thresholds, prompts, questions, routes, tools and edge guards. There is deliberately no way to patch a node's code. A variant that needs new code is a new node version. Arms are assigned by a deterministic hash before the first node runs, so any run can be replayed offline in the arm it got. A change that adds nodes can't be an arm, so it goes through `runShadow` instead.
</details>

<details>
<summary><b>Hypotheses and the statistics behind a verdict</b></summary>
<br>

A hypothesis is JSON, so a model can write one:

```jsonc
{
  "id": "stricter-gate-keeps-answers",
  "claim": "The challenger keeps the champion's answer on ≥ 90% of inputs.",
  "population": { "describe": "held-out tickets", "unit": "meta.user",
                  "split": { "salt": "stricter-gate", "holdout": 0.3, "use": "holdout" } },
  "metric":   { "ref": "exact_match@1", "prediction": "prediction.text", "truth": "truth" },
  "estimand": { "kind": "level", "arm": "challenger" },
  "test":     { "kind": "greater", "than": 0.9 },
  "plan":     { "minEffect": 0.05, "baseline": 0.95 },
  "guardrails": [{ "name": "cost", "metric": { "ref": "value@1", "prediction": "meta.cost_usd" },
                   "estimand": { "kind": "difference", "treatment": "challenger", "control": "champion" },
                   "test": { "kind": "less", "than": 0.0005 } }]
}
```

- **36 built-in metrics**: classification, probabilistic (log loss, Brier, CRPS), ranking (NDCG, MRR, MAP, Kendall), sets, regression, intervals and quantiles, and generic ones for cost, routes and human scores. Add your own with `defineMetric`, or write a per-row JSONata `expr`.
- **One decision rule.** *Supported* when the whole interval satisfies the claim, *refuted* when it all contradicts it, *inconclusive* otherwise. `greater`, `less` and `equivalent` use a 1 − 2α interval (TOST for equivalence). `different` uses 1 − α and is never refuted: to claim "no difference", make an `equivalent` claim.
- **Intervals chosen for you.** Wilson for a binary rate, Newcombe for an unpaired binary difference, Newcombe's paired method for a paired one (plus McNemar's exact p), and a seeded cluster bootstrap for everything else. Rows that share a `population.unit` are resampled together.
- **Preregistration.** `lockHypothesis` hashes the spec. `evaluateHypothesis` returns `invalid` if the hash moved, and drops rows recorded before the lock. Without a lock, a verdict is marked exploratory.
- **Power.** Every claim reports the smallest effect it could detect, and the sample size it would need for `plan.minEffect`. `planHypothesis` sizes a claim before any data exists.
- **Guardrails.** A supported claim with a refuted guardrail is *refuted*, and one with an unproven guardrail is *inconclusive*.

The engine is checked against simulations where the answer is known (`hypothesis.calibration.test.ts`):

| Check | Result |
|---|---|
| A/A, unpaired binary difference, α = 0.05 | 4.75% false positives |
| True rate exactly at the claimed bound | 2.8% (conservative) |
| Planted paired effect at the planned n | 0.79 detection vs 0.80 planned |
| Clustered A/A, unit declared vs ignored | 7% vs 57% false positives |
| 12 identical pairs | inconclusive, [−0.12, 0.12] (a naive bootstrap says [0, 0], supported) |
</details>

<details>
<summary><b>The run record, and run key vs run id</b></summary>
<br>

Every successful run hands observers one `RunRecord` with the same schema across all pipelines: pipeline and node versions, input hashes, every distribution with its option keys, every gate's branch, reason and resolved thresholds, per-node cost and time, skipped nodes with reasons, and a feature vector for training.

Two ids, an idea borrowed from LangGraph's thread vs checkpoint split:

```
run_key   the durable identity of the WORK     stable across retries   (you pass it)
run_id    the root trace id of THIS attempt    new on every retry
```

Feedback attaches to an attempt (a score can only attach to a trace), but the durable label carries `run_key`. A label written before a crash still joins after the retry. `run_key` is never null: with no key from the host, the attempt id stands in.
</details>

<details>
<summary><b>The full Langfuse mapping</b></summary>
<br>

The core imports no tracing vendor, but every concept was designed to bind to a real [Langfuse](https://langfuse.com) object:

| Manifest | Langfuse | Port |
|---|---|---|
| root `pipeline:<id>` span | trace; `run_id` is its id | `tracer` |
| `group(input)` | `session.id` | `tracer` |
| experiment arms | trace tags (`arm:<exp>=<arm>`, `shadow`) | `tracer` |
| `feedback[].score` | score and score config | `scores` |
| `feedback[].promoteVia` | a **lane** over a shared annotation queue | `queue` |
| `eval.dataset` + `eval.gateMetric` | dataset, dataset run and run scores | `dataset` |

**Lanes**, because annotation queues are capped per project: `promoteVia` names a lane, and lanes are unlimited. Each carries its own score config and resolves to one of two shared queues. Registering past the cap throws at load, not in production. A `CATEGORICAL` score passes its *label* as the value, and Langfuse derives the number from the linked config.
</details>

## Status

`0.x`. The core runs several production pipelines, and there is a [Python port](https://github.com/dipseth/decision-pipeline-python), but the API can still change between minor versions. Not built yet:

- Sequential (always-valid) testing, and false-discovery control across the many challengers a proposer can produce
- Prediction-powered inference, which corrects LLM-judge labels with a few human reads
- A replay harness (`mode: "replay"`). Everything it needs is already on the record
- Published npm and PyPI builds

## Develop

```bash
npm install
npm test              # vitest: 365 tests, no network
npm run type-check
```

The Python package lives in its own repo, [decision-pipeline-python](https://github.com/dipseth/decision-pipeline-python); port changes to `src/` there too.

`src/test-fixtures.ts` holds a complete example manifest, and `src/testing.ts` has the in-memory ports so your own app's tests can use the same fakes. Issues and PRs are welcome.

---

<p align="center">
  <sub>MIT © Seth Rivers &nbsp;·&nbsp; Built for and used in <a href="https://wereci.xyz">weReci</a></sub>
</p>
