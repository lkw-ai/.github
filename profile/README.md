# LKW — The AI Operations Layer for Logistics

**Workflows, dashboards and AI copilots on top of the systems logistics companies already run — built by engineers deployed inside the operation.**

Carriers, 3PLs and distributors run on legacy ERP/TMS/WMS, spreadsheets and WhatsApp. LKW is a vertical low-code platform for logistics — visual workflow engine, interface builder and AI copilot — that sits above that stack. We connect to it instead of replacing it.

```mermaid
flowchart LR
  ERP["ERP / TMS / WMS<br/>SAP · TOTVS · Bling · Tiny"] -->|lkw-connectors| P
  MQ["Message brokers<br/>AMQP · Kafka · MQTT · SQS"] -->|lkw-bridges| P
  P["LKW Platform<br/>workflow engine · interface builder · AI copilot"]
  DEV["Developers & ops scripts"] -->|lkw-sdk · lkw-cli| P
```

## Open-source building blocks

| Repo | What it is |
|---|---|
| [**lkw-sdk**](https://github.com/lkw-ai/lkw-sdk) | TypeScript SDK for the LKW REST API: typed payloads, auth, retries |
| [**lkw-cli**](https://github.com/lkw-ai/lkw-cli) | Command-line tool: bootstrap clients, manage workflows, fire triggers, import/export |
| [**lkw-connectors**](https://github.com/lkw-ai/lkw-connectors) | Typed clients for ERP/TMS/WMS systems used in logistics (SAP, TOTVS, Bling, Tiny) |
| [**lkw-bridges**](https://github.com/lkw-ai/lkw-bridges) | Adapters that turn messaging protocols (AMQP, Kafka, MQTT, SQS) into LKW webhooks |

The platform core is proprietary and runs as cloud or self-hosted (Docker, your infrastructure, your data).

## How we work

1. **Diagnostic (30 days, on-site).** We map every flow, exception and system in the operation.
2. **Implementation (1–3 months).** We build the highest-ROI automations and integrate the stack.
3. **Platform.** The customer's team runs and extends everything on LKW, with our AI copilot.

Built in Uberlândia, Brazil 🇧🇷 · Portuguese and English

**[lkw.digital](https://lkw.digital)** · engineering@lkw.digital
