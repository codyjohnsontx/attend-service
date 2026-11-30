# Hidden AI UI: Jev (TypeSafe) vs Vercel json-render vs Google A2UI

Date: 2026-11-30. Research for attend-service issue #7. All sources are primary (project repos, docs, licence files, pricing pages, press releases) unless marked otherwise; every claim carries the URL and the date it was read. Claims that could not be verified against a primary source are marked **unverified**.

## Answer in one paragraph

The three names are not alternatives to each other; they sit at different layers. **Jev** is a hosted, proprietary, pay-per-token *decision model* from TypeSafe AI (early access, $0.042 per million input tokens, REST API callable from C#, no self-hosting, no free tier found). It does not generate UI; it answers typed questions ("which of these candidates?", "show this or not?", "score this") with calibrated probabilities, so your code assembles the screen from a fixed set of parts. **json-render** (Vercel Labs, Apache-2.0) and **A2UI** (Google, Apache-2.0, 1.0 released 2026-11-11) are both *UI description formats plus React renderers*: the server emits JSON that names components from a developer-defined catalogue, the React side renders them from a registry, and the model (any LLM, or Jev) can only pick from that catalogue. Both are JSON on the wire, so a .NET backend can produce either; json-render's flat `Spec` is the simpler shape for an ASP.NET Core API to emit and has a React `Renderer` that accepts a spec object directly, while A2UI is a more formal transport-agnostic protocol with conformance suites but no official .NET SDK (community Blazor package targets v0.9). None of the three has a built-in "re-layout on click" feature: that behaviour is the ordinary loop of *user action -> server decides -> new spec -> React re-renders*, which A2UI formalises as `action` messages and which Apparite (Google's Jev-plus-A2UI example) and the community jev-ui library demonstrate. The honest baseline is a C# rules service that emits the same spec JSON with no model at all; it costs nothing, fits the hidden-AI principle, and lets Jev or an Azure/local LLM be dropped in later as an evaluator over the same candidate list without changing the React side.

## Comparison table

| | Jev (TypeSafe) | Vercel json-render | Google A2UI |
|---|---|---|---|
| What it is | Hosted "System One" decision model behind a REST API (Choice / Score / Noul / Box questions). Not a UI library. | Open-source generative-UI framework: catalogue (Zod) + flat JSON `Spec` + renderers (React and others) | Open protocol / spec: JSON messages that describe UI from a catalogue, streamed to renderers (React, Angular, Lit, Flutter, SwiftUI, Compose) |
| Publisher | TypeSafe AI (typesafe.ai) | Vercel Labs (Copyright 2025 Vercel Inc.) | Google A2UI Team; repo now under the `a2ui-project` GitHub org |
| Licence | Proprietary hosted service; website Terms of Use; DPA. No model weights published. | Apache-2.0 | Apache-2.0 |
| Backend fit for .NET | Good: plain HTTPS `POST https://api.typesafe.ai/v1/systemone` with Bearer key; official SDKs only Python and JS; community Apache-2.0 .NET SDK exists (Hawxy/TypeSafeAI.Net) | Workable: the `Spec` is a documented JSON shape; nothing in the docs requires a Node server, but all official examples are TypeScript and the AI-calling helpers (Vercel AI SDK, `experimental_composeSpec`) are JS-only | Workable but heavier: protocol is language-agnostic with YAML conformance suites; official agent SDKs are Python, TypeScript, Dart only; community .NET: A2UI.Blazor(.Server) 0.5.0-preview targets v0.9 |
| React needs | None itself. You render with your own components or via json-render / A2UI. | `@json-render/react` (`defineRegistry`, `Renderer spec={...}`, providers). Renderer takes a spec object directly. | `@a2ui/react` 0.16.1 + `@a2ui/web_core` (`MessageProcessor`, `Catalog`, `A2uiSurface`, `createComponentImplementation`); peer React 17/18/19, zod |
| Fixed catalogue only? | Yes by construction: Jev can only choose among options you send; it "cannot invent missing prose or data" | Yes: "AI can only use components in your catalog"; `catalog.validate()` rejects anything else | Yes: "Defining your own catalog allows you to restrict the agent to using exactly the components" you support |
| Reacts to user actions (not chat)? | Yes: input is arbitrary `state` (JSON/text), so a click, focused field or current work order is just state | Yes if your server builds the request from UI events; the library's own examples are prompt-driven. Client-side `setState` re-evaluates visibility without a model. | Yes: renderer -> agent `action` messages; state is sent "only when a specific User Action is triggered" |
| Model needed | Jev itself (hosted only) | Any LLM you call (examples use Vercel AI SDK), or Jev via Vercel AI Gateway (experimental), or no model at all (hand-built spec) | Any LLM via Agent SDK (GenAI SDK, ADK, A2A, Anthropic, OpenAI, LangChain listed), or a decision model such as Jev via custom code (Apparite); no model mandated |
| Cost | $42 per billion input tokens ($0.042 / M); output free; no free tier found; rate limits per org; early access | Library free. Model cost is whatever you call. Vercel AI Gateway: no markup, free tier for a subset of models | Library free. Model cost is whatever you call. |

## 1. Jev (TypeSafe AI)

**What it is.** TypeSafe describes itself as "an AI lab building machine-native intelligence infrastructure for automation" and Jev as "TypeSafe's first public System One Model, optimized for automation": "Send Jev structured questions and get typed decisions with probabilities and confidence that your software can act on." (https://typesafe.ai/, read 2026-11-30.) The launch post, dated 2026-09-15, says "Our first public model is Jev, available today in early access" and that developers are being moved off a waitlist; it also says Jev "trades away string generation" and is "a frontier-intelligence function call: unstructured state in, typed probabilistic decisions out." (https://typesafe.ai/blog/introducing-system-one-models-and-jev, read 2026-11-30.) The docs list four question types: Choice (returns choice, probabilities, confidence), Score (score, probabilities, confidence), Noul (0 to 1 truth of a statement), Box (image bounding box). Several questions can go in one request and are "evaluated independently" in parallel. (https://docs.typesafe.ai/, read 2026-11-30.)

**Confirms the charting claim.** Jev picks from predefined options rather than generating UI. The jaggedness page states "Jev is not trained to generate text" and that forcing it to via chained choices "will not work well and will be very slow". (https://docs.typesafe.ai/model-jaggedness/jev-1.13, read 2026-11-30.)

**Models, limits, pricing.** `jev-1.14.0` (available from 2026-10-14) and `jev-1.13.0`; aliases `jev-latest` and `jev-preview` both point to 1.14. "$42 per Btok, or $0.042 per Mtok." "You pay per input token. Output tokens are free." Per-request context 64k, per-question 32k (262k with a danger-zone header, slower and less accurate). Endpoint `POST /v1/systemone`. Rate limits are per organisation in tokens/sec and requests/sec, shown in the console; higher limits on custom/enterprise plans. "Jev is not fine-tuned or LoRA-adapted with customer data" and "Jev is not trained on customer requests or responses." (https://docs.typesafe.ai/models, read 2026-11-30.) The same price appears on the home page and the launch post.

**Free tier.** None is mentioned on typesafe.ai, the launch post, the models page or the quickstart. Whether the console grants trial credits on sign-up is **unverified** (console requires login).

**Callable from .NET.** The quickstart shows a complete request with no SDK: `POST https://api.typesafe.ai/v1/systemone`, `Authorization: Bearer <API_KEY>`, JSON body `{ "state": ..., "model": "jev-latest", "questions": { "<id>": { "type": "choice|score|noul|box", "instructions": "...", "criteria": "..." } } }`, and says "The Bash tab above shows the complete HTTP request without an SDK." Official SDKs: Python (`typesafe-sdk`, 3.10+) and JavaScript/TypeScript (`@typesafe-ai/sdk`, Node 22+). (https://docs.typesafe.ai/quickstart, read 2026-11-30.) A community .NET SDK exists: Hawxy/TypeSafeAI.Net, Apache-2.0, "Copyright 2026 JT", targets net8.0 and net10.0, packages `TypeSafeAI` and `TypeSafeAI.Extensions.AI` (Microsoft.Extensions.AI guardrail/router/AIFunction adapters), explicitly "a community SDK and is not affiliated with or endorsed by TypeSafe AI"; 12 commits, 6 stars at time of reading. (https://github.com/Hawxy/TypeSafeAI.Net, read 2026-11-30.) Given how small the API surface is, a hand-written `HttpClient` call is a reasonable alternative.

**Self-hosting.** Not offered anywhere in the docs read; the models page describes only the hosted endpoint. Treat as hosted-only. **Unverified** whether any on-prem option exists on enterprise plans.

**Legal.** The published Terms of Use cover the website only and say separate agreements govern products; last updated 2026-09-19. (https://typesafe.ai/legal/terms, read 2026-11-30.) The DPA (last updated 2026-04-24) gives no fixed retention period ("retained for as long as necessary taking into account the purpose of the Processing") and points to trust.typesafe.ai/subprocessors for subprocessors. (https://typesafe.ai/legal/data-processing, read 2026-11-30.) For a dealership app this matters because work-order and customer data would be sent as `state`.

**What Jev is bad at (relevant to work orders and parts).** From the jaggedness page: it reads the question literally; "struggles with tasks that require numeric precision"; reads dates as text so ordering and windows are unreliable; "does not count reliably"; "leans toward the option that comes first" in a Choice; accuracy "falls as the state grows with content unrelated to the decision"; injected or misleading content in state can shift answers. (https://docs.typesafe.ai/model-jaggedness/jev-1.13, read 2026-11-30.) So: arithmetic, part counts, dates and totals stay in C#; Jev only picks and ranks.

**Via Vercel AI Gateway.** Jev is listed as `typesafe-ai/jev` at "$0.042/1M input tokens", 32,000 token context. (https://vercel.com/ai-gateway/models/jev, read 2026-11-30.) AI Gateway "charges no markup and no platform fee on tokens"; every team gets a free tier covering "a subset of models" with lower rate limits. (https://vercel.com/docs/ai-gateway/pricing, last_updated 2026-09-08, read 2026-11-30.) Whether Jev is in the free-tier subset is **unverified**.

**Verified third-party uses.**
- Workday: the 2026-10-13 press release says Sana is "Powered by Jev, a cutting-edge new intelligence model from TypeSafe AI" and "With Jev, Sana can generate forms, calendars, approval cards, visualizations, and other interactive experiences in real time". (https://newsroom.workday.com/2026-10-13-Sana-Is-the-New-Workday-Home-A-Dynamic-Agentic-Experience-Built-to-Finish-the-Work,-Not-Just-Answer-Questions, read 2026-11-30.) Note the word "generate" is Workday's; since TypeSafe says Jev cannot generate text or JSON, Sana's screens must be assembled by Workday code from Jev decisions. That reconciliation is my inference, not a Workday statement.
- CopilotKit Open Intelligent UI: MIT licence; Jev is a "visualization router" that "selects the renderer and visualization for each user turn" using `jev-latest` and `TYPESAFE_API_KEY`; "Jev selects A2UI for basic tables and Open Generative UI for charts". It is chat-first ("opens directly to chat"), Next.js front end plus a Python FastAPI agent, default model `chat-latest` (OpenAI alias). (https://github.com/CopilotKit/OpenIntelligentUI, read 2026-11-30.) So the charting claim is confirmed, with the caveat that it is a chat product.
- Google A2UI: Google's 2026-10-27 post describes Jev as a System One model answering "yes/no, choice, or score" questions "usually in about 100 to 300 ms" and shows it driving A2UI in the Apparite example; it also states "A2UI Agent SDKs, don't include a decision model inference format yet." (https://developers.googleblog.com/fast-reliable-a2ui/, read 2026-11-30.)
- Vercel json-render: experimental `experimental_composeSpec` / `experimental_createEvaluator` in `@json-render/core` since v0.21.0 use Jev through Vercel AI Gateway (`AI_GATEWAY_API_KEY`; "No separate TypeSafe key is required"). Your app supplies "atomic element candidates" (component name, concrete props, state bindings, allowed actions); Jev "selects which candidates to include, their order, and their placement" and "does not generate a full page template"; "cannot invent missing prose or data." APIs are experimental, pin exact versions. Default evaluation timeout 10 s. (https://json-render.dev/docs/jev, read 2026-11-30.)

**Rough cost for this app (estimate, not a quote).** Billing is per input token; whether a shared `state` is billed once per request or once per question is **unverified** from the docs read. If one screen decision sends about 3,000 input tokens (work-order summary plus 10 to 20 candidate descriptions), that is about $0.000126 per decision at $0.042/M; 1,000 decisions a day is about $0.13 a day, roughly $4 a month. Even at 10x that, it is single-digit dollars a month, but it is a recurring external bill and an early-access dependency.

## 2. Vercel json-render

**What it is.** "The Generative UI framework": "Generate dynamic, personalized UIs from prompts without sacrificing reliability." You `defineCatalog` with Zod prop schemas and an allowed-actions list; "AI can only use components in your catalog"; `catalog.prompt()` produces the system prompt. Renderers listed: React, Vue, Svelte, Solid, React Native, Ink, React Three Fiber, Remotion, React PDF, React Email, Image, Chat SDK; component kits for shadcn/ui (36 components); state adapters (Redux, Zustand, Jotai, XState). Built-in `setState` action "updates the state model directly, which re-evaluates visibility conditions and dynamic prop expressions." 19.9k stars at time of reading. (https://github.com/vercel-labs/json-render, read 2026-11-30.)

**Licence.** Apache License 2.0, "Copyright 2025 Vercel Inc." (https://raw.githubusercontent.com/vercel-labs/json-render/main/LICENSE, read 2026-11-30.)

**Age and release cadence.** `@json-render/core` was created on npm 2026-01-14; latest 0.23.2 published 2026-11-19; 39 versions; licence Apache-2.0. (https://registry.npmjs.org/@json-render/core, read 2026-11-30.) Still pre-1.0 after ten months, with experimental APIs that "may change in any release".

**The spec (what a .NET server would emit).** `Spec { root: string | null; elements: Record<string, UIElement>; state?: Record<string, unknown> }` and `UIElement { type; props; children?: string[]; slots?; visible?; on?; repeat? }`; "Elements are stored as a flat map with string keys." `catalog.validate(spec: unknown)` accepts arbitrary input. (https://json-render.dev/docs/api/core, read 2026-11-30.)

**React side.** `defineRegistry` maps catalogue types to React components (receiving `props`, `children`, `emit`, `on`, `loading`); `<Renderer spec={Spec} registry={...} />` takes the spec object directly; `ActionProvider handlers={...}`; `useUIStream({ api })` is optional and only for streaming from an endpoint. (https://json-render.dev/docs/api/react, read 2026-11-30.)

**Backend fit for .NET.** No page read says a Node server is required, and no page says any server is allowed. The quick start's only server is a Next.js route calling `streamText` (Vercel AI SDK API shape) with `'anthropic/claude-haiku-4.5'`. (https://json-render.dev/docs/quick-start, read 2026-11-30.) Because `Renderer` accepts a plain spec and `validate` accepts `unknown`, an ASP.NET Core endpoint returning Spec JSON is viable; that is an inference from the API docs, not a documented deployment mode. The streaming wire format ("SpecStream", JSONL patches) is described only in secondary sources and a GitHub issue reporting a docs mismatch; **unverified** from primary docs. For click-driven updates streaming is unnecessary: fetch a new spec per event.

**Charting claim check.** "Has an AI compose UI from a developer-defined component catalogue": the site has a `/playground` with a component-catalogue panel and the library has `experimental_composeSpec`; the home page says "AI generates JSON constrained to your catalog". (https://json-render.dev/, read 2026-11-30.) Accurate in substance; the compose API is experimental and TypeScript-only.

**Cost.** Library free. Model cost is separate and optional.

## 3. Google A2UI

**What it is.** Announced 2025-12-15 at v0.8 as "a declarative data format, not executable code"; the UI is "a flat list of components that reference each other by ID"; "The agent can only request to render components from that catalog"; Apache 2.0. (https://developers.googleblog.com/en/introducing-a2ui-an-open-project-for-agent-driven-interfaces/, read 2026-11-30.) 1.0 was announced 2026-11-11 as "the first stable version of our open protocol for generative UI", adding bidirectional function calls, accessibility support and swappable inference formats; renderers React, Angular, Lit, Flutter, SwiftUI, Jetpack Compose (Compose still at 0.9.1, 1.0 "coming soon"); agent SDKs Python, TypeScript, Dart. (https://developers.googleblog.com/en/a2ui-1-0-generative-ui, read 2026-11-30.) The charting date is confirmed.

**Repo and licence.** The repository is now `a2ui-project/a2ui` (github.com/google/A2UI redirects there); README: "A2UI is an Apache 2.0 licensed project"; "expresses UI using data, not code". (https://github.com/google/A2UI, read 2026-11-30.) LICENSE is Apache-2.0 with the template copyright line and an MIT notice for a vendored script. (https://raw.githubusercontent.com/a2ui-project/a2ui/main/LICENSE, read 2026-11-30.) `versions.json`: v1.0 "current", v0.9.1 and v0.9 "previous", v0.8 "deprecated". (https://raw.githubusercontent.com/a2ui-project/a2ui/main/specification/versions.json, read 2026-11-30.) Note: the v1.0 spec page header reads "Version: 1.0 · Status: Current · Created: Nov 20, 2025 · Last Updated: Jun 8, 2026", which predates the 2026-11-11 announcement; I could not reconcile the dates and record it as a discrepancy.

**Spec v1.0 mechanics.** Agent -> renderer: `createSurface`, `updateComponents`, `updateDataModel`, `deleteSurface`, plus `callRendererFunction` / `agentFunctionResponse`. Renderer -> agent: `action`, `callAgentFunction`, `rendererFunctionResponse`, `error`. Catalogues: "Defining your own catalog allows you to restrict the agent to using exactly the components" your app supports. User actions: an `action` message "is sent when a user interacts with a component that has an agent action defined"; "The updated state is sent to the agent only when a specific User Action is triggered." Transport: "designed to be transport-agnostic"; "Communication occurs via a stream of JSON objects"; named bindings AG-UI, A2A, MCP, SSE, WebSockets, REST. (https://a2ui.org/specification/v1.0-a2ui/, read 2026-11-30.)

**Backend fit for .NET.** Official SDKs: Core in TypeScript, Python, Dart, Swift, Kotlin; Agent SDK in TypeScript, Python, Dart (Kotlin legacy for v0.8/0.9 JVM). No .NET, C# or Java SDK. The page invites readers to "implement a conformance-verified Core or Agent SDK in Go, Rust, C#, or another language" following "the language-agnostic specifications" in blueprints/modules and YAML conformance suites. (https://a2ui.org/concepts/sdks/, read 2026-11-30.) Community .NET: `A2UI.Blazor` 0.5.0-preview, MIT, owner "23min", "Targets" A2UI v0.9, with `A2UI.Blazor.Server` offering "Fluent builders, stream writer, ASP.NET Core middleware"; not official. (https://www.nuget.org/packages/A2UI.Blazor, read 2026-11-30.) `a2ui-net.Core` 0.3.0 also exists on NuGet; contents **unverified**. Practically, a .NET server would hand-write the JSON messages against the spec; feasible but more surface than json-render's single `Spec` object.

**React side.** `@a2ui/react` 0.16.1, Apache-2.0, peer deps React ^17 || ^18 || ^19 and zod. (https://unpkg.com/@a2ui/react/package.json, read 2026-11-30.) Usage: `MessageProcessor` from `@a2ui/web_core` fed with messages, `A2uiSurface` renders each surface, custom components via `createComponentImplementation(api, render)` grouped in `new Catalog(id, '1.0', components, functions)`; actions "resolved into ready-to-call functions" that notify the server. (https://unpkg.com/@a2ui/react/README.md, read 2026-11-30.)

**Model.** The quickstart's agent is Python and lists GenAI SDK, ADK, A2A, Anthropic, OpenAI and LangChain as ways to call a model; transport in the sample is SSE. (https://a2ui.org/quickstart/, read 2026-11-30.) No model is mandated. Google's own path for Jev is code-assembled (Apparite), since the SDKs lack a decision-model format.

**Cost.** Protocol and renderers free. Model cost separate.

## 4. The "UI state changes live on what the user clicks" pattern

No page read documents this as a named feature of Jev, json-render or A2UI. The closest primary evidence:

1. **Apparite (jev2ui)**, Apache-2.0, by dglazkov, linked from Google's A2UI post as the Jev example. "Jev decides, Gemini writes, code assembles, a DESIGN.md paints." Jev picks the screen archetype and blocks; code builds the A2UI tree; the tree is "on screen at around 200 ms"; "Tap it and the screen is made, in the same app, in the same second and a half." But "Button and form events are only logged in the trace; nothing handles them" and it is a design mock tool, "not an app". (https://github.com/dglazkov/jev2ui, read 2026-11-30.) This is the most likely thing the owner saw: tapping produces a new Jev-decided screen almost instantly. **Unverified** that this is the specific demo.
2. **jev-ui** (community, MIT, etweisberg): `<Branch>` picks a subtree, `<Rank>` orders a list, `<Gate>` shows an affordance, `useScore` returns a number, all from Jev judgments over app state plus ambient telemetry (`recent_actions`, `time_spent`, banded into words because Jev "does not count reliably"); re-resolution happens when state changes. (https://github.com/etweisberg/jev-ui and https://docs.jev-ui.dev/, read 2026-11-30.) This is the closest match to "UI shaped by what the user is doing, no chat".
3. **A2UI's own loop**: renderer `action` -> agent -> `updateComponents`. Click-driven re-layout is the protocol's normal cycle; what changes the layout is whatever sits behind the agent endpoint. (Spec v1.0, above.)
4. **json-render's `setState`** re-evaluates `visible` conditions and dynamic props on the client with no model call at all (README, above). That is the rules baseline, not AI.
5. **Workday Sana** is request-driven ("natural-language requests"), not click-driven, per the press release.

Name for the pattern: the three vendors call the family "generative UI"; TypeSafe and Google call the model role a "System One" or "decision model"; Google calls the Jev route a "decision model inference format". There is no standard name for the click-driven variant; "decision-model-driven adaptive layout" describes it. Architecturally it is: UI event -> server builds candidate list -> model picks/ranks -> server emits spec -> React renders from a fixed registry.

## 5. Baseline: C# rules, no model

Design: an ASP.NET Core `ScreenPolicy` service takes the current work order (status, vehicle, line items, parts availability, customer history) and the UI event (selected line, focused field, button) and returns a layout spec in the same JSON shape the React renderer already consumes (json-render `Spec` or A2UI messages). The React side renders from a fixed registry and never knows whether rules or a model chose the layout. Cost: zero, no external dependency, deterministic, testable with ordinary unit tests, no customer data leaves Azure. This directly satisfies "hidden AI" because the user sees only panels appearing and reordering.

Upgrade path without rework: keep the candidate list and the spec format; replace the rule that *chooses among candidates* with an evaluator interface (`IScreenEvaluator`) that can be (a) rules, (b) Jev Choice/Score/Noul over REST, (c) an LLM through `Microsoft.Extensions.AI` `IChatClient` (unified abstraction over providers, packages `Microsoft.Extensions.AI` and `.Abstractions`; https://learn.microsoft.com/en-us/dotnet/ai/microsoft-extensions-ai, ms.date 2026-09-14, read 2026-11-30) pointed at Azure OpenAI or a local Ollama (MIT; https://raw.githubusercontent.com/ollama/ollama/main/LICENSE, read 2026-11-30). Rules remain the fallback when the model is slow, low-confidence or down.

What rules cannot do that the model approaches can:
- Rank or shortlist among many candidates on fuzzy criteria (which 3 of 40 parts panels to surface for "grinding noise on left turns"), where enumerating rules is impractical.
- Read free text (customer complaint, technician notes) and map it to panels; rules need keywords.
- Adapt to an individual advisor's recent behaviour without someone hand-coding each adaptation.
- Cover unanticipated combinations of vehicle, job and customer without a rule for each.
- Cost of rules is maintenance: every new panel or edge case is a code change.

What the model approaches cannot do that rules can: guarantee a given panel always appears for a legal or safety reason; do arithmetic, counting and date logic (Jev explicitly cannot; LLMs are unreliable); run with zero latency and zero per-call cost; work offline.

## 6. Model and cost options behind json-render or A2UI

- **Jev**: $0.042/M input, output free, hosted only, early access, no free tier found (above).
- **Azure OpenAI / Microsoft Foundry**: the quotas doc defines "Free Tier (Tier 0)" as a *quota* tier (rate limits), not a zero-cost tier; Tier 0 lists e.g. gpt-4.1-mini at 200 RPM / 200k TPM; Tier 0 subscriptions "aren't eligible for quota increases"; the batch-quota tables show "N/A" for "Azure for Students, free trials". (https://learn.microsoft.com/en-us/azure/ai-foundry/openai/quotas-limits, ms.date 2026-08-20, read 2026-11-30.) The Azure free account gives "$200 credit" to use "within 30 days" and does not list Azure OpenAI or Foundry Models among the free services. (https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account, read 2026-11-30.) Whether a free-trial subscription can deploy an OpenAI model at all is **unverified** (community Q&A says often 0 TPM). Price: the Azure retail-prices API returned only fine-tuned meters for gpt-4.1-nano in eastus2: input $0.0001 per 1K ($0.10/M), output $0.0004 per 1K ($0.40/M) (https://prices.azure.com/api/retail/prices?$filter=contains(meterName,'4.1-nano') and armRegionName eq 'eastus2', read 2026-11-30); the base-model meter was not returned and the public pricing page rendered placeholders, so the base nano price is **unverified** here. Expect roughly nano-class pricing, i.e. a few dollars a month at this app's volume, pay-as-you-go.
- **GitHub Models**: retired 2026-07-30; not an option. (https://docs.github.com/en/github-models/use-github-models/prototyping-with-ai-models, read 2026-11-30.)
- **Local model (Ollama, MIT)**: free, but Azure free tiers do not host it; only viable on a dealership PC or dev box. Small local models can emit catalogue-constrained JSON for json-render; quality at this size is **unverified** by me.
- **Vercel AI Gateway**: no markup, free tier for a subset of models, rate limited; requires a Vercel team account. Jev's inclusion in the free subset **unverified**.

## 7. Recommendation for attend-service

1. Adopt the *spec-from-server* architecture now with no model: C# `ScreenPolicy` emits json-render `Spec` JSON; React renders with `@json-render/react` from a fixed registry of the app's own work-order and parts components. json-render is chosen over A2UI for the first cut because its spec is a single flat object the .NET API can emit and validate, and `Renderer` takes it directly; A2UI's extra message types, surfaces and transport bindings buy nothing until there is an actual agent. Keep the candidate list and spec format stable so A2UI could replace it later if an agent integration is wanted.
2. Add an `IScreenEvaluator` seam. First real model candidate is Jev over REST from C# (cheap, fast, fits "pick from fixed parts"), gated behind confidence thresholds with rules as fallback. Flag: recurring cost (cents to low dollars a month), early-access vendor, data leaves Azure to api.typesafe.ai, hosted only.
3. Do not take on json-render's `experimental_composeSpec` or A2UI's Python/TS agent SDKs: both force a JavaScript or Python server beside the .NET API.

## Open questions

- Does the TypeSafe console grant any free credits on sign-up, and is early access still waitlisted? (Login required; not checked.)
- Is Jev's shared `state` billed once per request or once per question when a request carries many questions?
- Is Jev in Vercel AI Gateway's free-tier model subset?
- Can an Azure free-trial subscription deploy any Azure OpenAI model (community reports say 0 TPM)? What is the base gpt-4.1-nano Azure retail price (only fine-tuned meters were returned)?
- Why does the A2UI v1.0 spec page say "Last Updated: Jun 8, 2026" when 1.0 was announced 2026-11-11?
- What exactly does json-render's `useUIStream` expect on the wire (JSONL patches per secondary sources; primary docs do not say)? Not needed if specs are fetched per event.
- TypeSafe subprocessors and hosting region (trust.typesafe.ai not read).

## Sources (all read 2026-11-30)

TypeSafe / Jev
- https://typesafe.ai/
- https://typesafe.ai/blog/introducing-system-one-models-and-jev
- https://docs.typesafe.ai/
- https://docs.typesafe.ai/models
- https://docs.typesafe.ai/quickstart
- https://docs.typesafe.ai/model-jaggedness/jev-1.13
- https://docs.typesafe.ai/patterns
- https://docs.typesafe.ai/demos
- https://typesafe.ai/legal/terms
- https://typesafe.ai/legal/data-processing
- https://vercel.com/ai-gateway/models/jev
- https://vercel.com/docs/ai-gateway/pricing
- https://github.com/Hawxy/TypeSafeAI.Net (community)
- https://github.com/etweisberg/jev-ui and https://docs.jev-ui.dev/ (community)
- https://github.com/dglazkov/jev2ui (Apparite)
- https://newsroom.workday.com/2026-10-13-Sana-Is-the-New-Workday-Home-A-Dynamic-Agentic-Experience-Built-to-Finish-the-Work,-Not-Just-Answer-Questions
- https://github.com/CopilotKit/OpenIntelligentUI

Vercel json-render
- https://github.com/vercel-labs/json-render
- https://raw.githubusercontent.com/vercel-labs/json-render/main/LICENSE
- https://registry.npmjs.org/@json-render/core
- https://json-render.dev/
- https://json-render.dev/docs/quick-start
- https://json-render.dev/docs/api/core
- https://json-render.dev/docs/api/react
- https://json-render.dev/docs/jev

Google A2UI
- https://developers.googleblog.com/en/introducing-a2ui-an-open-project-for-agent-driven-interfaces/
- https://developers.googleblog.com/fast-reliable-a2ui/
- https://developers.googleblog.com/en/a2ui-1-0-generative-ui
- https://github.com/google/A2UI (redirects to a2ui-project/a2ui)
- https://raw.githubusercontent.com/a2ui-project/a2ui/main/LICENSE
- https://raw.githubusercontent.com/a2ui-project/a2ui/main/specification/versions.json
- https://a2ui.org/specification/v1.0-a2ui/
- https://a2ui.org/concepts/sdks/
- https://a2ui.org/quickstart/
- https://unpkg.com/@a2ui/react/package.json and https://unpkg.com/@a2ui/react/README.md
- https://www.nuget.org/packages/A2UI.Blazor (community)

Azure / .NET / local
- https://learn.microsoft.com/en-us/azure/ai-foundry/openai/quotas-limits
- https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account
- https://prices.azure.com/api/retail/prices (gpt-4.1-nano meters, eastus2)
- https://learn.microsoft.com/en-us/dotnet/ai/microsoft-extensions-ai
- https://docs.github.com/en/github-models/use-github-models/prototyping-with-ai-models
- https://raw.githubusercontent.com/ollama/ollama/main/LICENSE
