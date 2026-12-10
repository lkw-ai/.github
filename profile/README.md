<div align="center">

# LKW — The AI Operations Layer for Logistics

**Workflows, interfaces and AI copilots on top of the systems logistics companies already run —<br/>built by engineers deployed inside the operation.**

[Website](https://lkw.digital) · [SDK](https://github.com/lkw-ai/lkw-sdk) · [CLI](https://github.com/lkw-ai/lkw-cli) · [Connectors](https://github.com/lkw-ai/lkw-connectors) · [Bridges](https://github.com/lkw-ai/lkw-bridges)

![License](https://img.shields.io/badge/open_source-Apache_2.0-1512A8)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Deploy](https://img.shields.io/badge/deploy-cloud_%7C_self--hosted-8FA2FF)
![Languages](https://img.shields.io/badge/UI-English_%7C_Portugu%C3%AAs-1512A8)

<img src="assets/workflow-editor.png" alt="LKW workflow editor: freight audit workflow with AI copilot suggestion" width="900"/>

</div>

## Why LKW

Carriers, 3PLs and distributors run on legacy ERP/TMS/WMS, spreadsheets and WhatsApp. Every integration becomes a months-long IT project, and every exception is someone re-typing data late at night. Generic automation tools don't fix it: the hard part isn't the canvas, it's knowing where the operation actually breaks.

LKW is a **vertical low-code platform for logistics** that sits **above** the existing stack. We connect to it instead of replacing it. Our forward-deployed engineers map the real process, build the automations on LKW, and hand over a platform the customer's team keeps evolving.

**Running in production today at carriers, distributors and agribusiness operators in Brazil.**

## The platform

| | |
|---|---|
| **Process mapping** — map the operation as it is (AS-IS), mark pain points and opportunities, and generate automations from the map with AI. | <img src="assets/process-map.png" alt="Process map" width="420"/> |
| **Workflow engine** — visual editor with logistics-native nodes (freight calculation, routing, CEP/geocoding, document validation), LLM steps, versioning and an AI copilot that reviews the flow. | <img src="assets/workflow-control-tower.png" alt="Control tower workflow" width="420"/> |
| **Interface builder** — control towers, forms and dashboards on top of workflow data, for the ops team that runs the day. | <img src="assets/interface-builder.png" alt="Control tower interface" width="420"/> |

**AI included.** Cloud plans ship with **Quasar 1**, LKW's managed model, or bring your own key (OpenAI, Anthropic, Google, and others). Self-hosted runs entirely on your infrastructure; your data never leaves.

## Architecture

```mermaid
flowchart LR
  ERP["ERP / TMS / WMS<br/>SAP · TOTVS · Bling · Tiny"] -->|lkw-connectors| P
  MQ["Message brokers<br/>AMQP · Kafka · MQTT · SQS"] -->|lkw-bridges| P
  P["LKW Platform<br/>process maps · workflow engine<br/>interface builder · AI copilot"]
  DEV["Developers & ops scripts"] -->|lkw-sdk · lkw-cli| P
  P --> OUT["Ops teams<br/>control towers · dashboards · alerts"]
```

Customer-specific integration lives at the edges (**bridges** and **connectors**), never in the core. One platform, many operations.

## Open-source building blocks

| Repo | What it is |
|---|---|
| [**lkw-sdk**](https://github.com/lkw-ai/lkw-sdk) | TypeScript SDK for the LKW REST API: typed payloads, auth refresh, retries, fluent workflow builder |
| [**lkw-cli**](https://github.com/lkw-ai/lkw-cli) | Command-line tool: bootstrap clients, manage workflows, fire triggers, import/export |
| [**lkw-connectors**](https://github.com/lkw-ai/lkw-connectors) | Typed clients for ERP/TMS/WMS systems used in logistics (SAP, TOTVS, Bling, Tiny) |
| [**lkw-bridges**](https://github.com/lkw-ai/lkw-bridges) | Adapters that turn messaging protocols (AMQP, Kafka, MQTT, SQS) into LKW webhooks |

### Workflows as code

```ts
import { LkwClient, workflow, n } from '@lkw-ai/sdk';

const lkw = new LkwClient({ apiBaseUrl: 'https://api.lkw.digital', bearerToken });

const wf = workflow('CEP lookup + freight')
  .add(n.httpTrigger('In'))
  .add(n.cepLookup('CEP', { cep: '{{$input.body.cep}}' }))
  .add(n.freightCalc('Freight', { distanceKm: 500, peso_kg: 1000 }))
  .add(n.respond())
  .chain()
  .build();

await lkw.workflows.create(projectId, wf);
```

## How we work

1. **Diagnostic (30 days, on-site).** We walk the floor, map every flow, exception and system, and deliver an automation catalog with ROI.
2. **Implementation (1–3 months per area).** We build the highest-ROI automations and integrate the stack.
3. **Platform.** The customer's team runs and extends everything on LKW, with our AI copilot.

## What we're building next

- **Autonomous routing:** order ingestion, route optimization (VRP), fleet allocation and cost validation under human supervision.
- **More connectors and bridges** for the ERPs and brokers logistics actually runs on.
- **Quasar**, our logistics-tuned AI layer, across documents, exceptions and driver triage.

<div align="center">

Built in Uberlândia, Brazil 🇧🇷 · **[lkw.digital](https://lkw.digital)** · engineering@lkw.digital

</div>
