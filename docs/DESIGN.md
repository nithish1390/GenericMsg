# Generic Message Architecture: Design Notes

This document records how the design was reached and the decisions taken along the way.

## 1. Problem

A middleware layer connects many end systems. Each system sends and receives its own formats:

- ISO 20022: pain, pacs, camt
- SWIFT MT
- HTTP / JSON APIs, CSV files, XML, free text, proprietary formats

Message versions also differ by country. For example, India uses pain.001.001.06 and pain.001.001.09,
while other countries use pain.001.001.12. The same applies to every message type.

Goals:

- One generic message structure that every flow uses.
- Dynamic name / value properties on every message.
- Minimal mapping impact when a new message type, version, country or channel is onboarded.
- Each adapter, the transformation logic and common logging run as separate pods.
- All mapping and transformation logic in **one** pod.

## 2. Message flow pattern

```
System A ⇄ [System A adapter] ⇄ GMS ⇄ [Transformation] ⇄ GMS ⇄ [System B adapter] ⇄ System B
```

| Component | Responsibility |
|---|---|
| End-system adapter (inward and outward) | Transport, encryption / decryption, signature verify / sign, proprietary wire handling, wrap the original message in GMS. No mapping. |
| Transformation | All mappings and logic. Always receives and emits GMS. |
| Logging service | Consumes audit events asynchronously and stores them. |

## 3. Generic Message Structure (GMS)

### How it evolved

| Version | Change |
|---|---|
| v1.0 | Envelope with Header, Transport, Payload (Format + Content), Security, Properties, Attachments, Status, Audit. |
| v1.1 | Added `Country` and `BusinessDomain` to the header, and a `CANONICAL` payload family. |
| **v2.0 (current)** | Payload always carries the **original message**. Canonical removed from the wire. Added `Processing`. |

### v2.0 structure

```
GenericMessage (version="2.0")
├── Header       MessageId, CorrelationId, ParentMessageId, BusinessRef, CreationDateTime,
│                Direction (INWARD/OUTWARD), FlowStage, InterfaceId, Country, BusinessDomain,
│                Source, Target*, Priority, Environment, RetryCount, ExpiryDateTime
├── Transport    Protocol, Method, Uri, StatusCode, FileName, Headers (optional)
├── Payload
│   ├── Format   Family, MessageType, Version, Variant, SchemaRef, MediaType, Charset,
│   │            Delimiter, HasHeaderRow
│   └── Content  one of: Xml | Text (CDATA) | Binary (Base64) | Reference (claim check)
├── Processing   RouteId, SourceFormat, TargetFormat, RuleSet, MappingVersion, TargetQueue
├── Security     Encrypted, EncryptionAlgo, KeyAlias, Signed, SignatureAlgo,
│                SignatureStatus, CertificateRef, SchemaValidated
├── Properties   <Property name type scope sensitive>value</Property>
├── Attachments  Attachment id: FileName, MediaType, Content
├── Status       Code (RECEIVED/TRANSFORMED/DELIVERED/REJECTED/FAILED), Errors
└── Audit        Step seq / component / action / timestamp / formatIn / formatOut
```

### How each format is carried

| Format | Content element |
|---|---|
| pain, pacs, camt, proprietary XML | `Xml`: embedded natively, keeps its own namespace |
| SWIFT MT, JSON, CSV, fixed-length, free text | `Text`: CDATA |
| Encrypted, compressed, PDF | `Binary`: Base64 |
| Large files | `Reference`: storage location |
| HTTP request details | `Transport` (headers, method, URI) |

### Dynamic properties

Each `Property` has a `name` and a value, plus:

- `type`: STRING, INTEGER, DECIMAL, BOOLEAN, DATE, DATETIME, JSON
- `scope`: FLOW (end to end), STAGE (current component only), TRANSPORT (set on outgoing connection)
- `sensitive`: masked in logs when true

### Traceability

Every message in one business flow shares a `CorrelationId`. Each outward GMS points to the
inward GMS it came from through `ParentMessageId`. `Processing` records which route and mapping
version produced the output.

## 4. Handling multiple versions and countries

### Options considered

| Option | Verdict |
|---|---|
| Direct mapping per version pair (06 → 09, 06 → 12, ...) | Rejected: mappings grow as N × M. |
| Strict canonical model per domain (Canonical Payment XSD) | Considered: N + M mappings, but one schema per domain to maintain. |
| Role-based generic canonical (Refs, Dates, Amounts, Parties, Accounts, Agents, Codes, Texts, Fields, Items) | Proved in a prototype: one schema for every message type, mapping driven by a CSV sheet. |
| **Original message on the wire, mapping only inside the transformation pod** | **Chosen.** |

### Why the canonical left the wire

A canonical payload on the wire meant transformation work was spread across several pods.
Keeping the original message in GMS means adapters never map anything and all mapping sits in one pod.
The transformation pod can still use an in-memory model internally. That is an internal choice and
does not change GMS.

### Config-driven versions

- The message version is read from the ISO 20022 namespace; the country from the GMS header.
- XML namespaces are stripped before mapping, so one XPath serves every version.
- Only paths that differ between versions get version-specific rows. In the prototype, pain.001
  v06, v09 and v12 shared 32 mapping rows and only 5 differed, for example:

```
XML,pain.001,06,   ITEM,../ReqdExctnDt,    Date[EXECUTION]
XML,pain.001,09|12,ITEM,../ReqdExctnDt/Dt, Date[EXECUTION]
XML,pain.001,09|12,ITEM,PmtId/UETR,        Ref[UETR]
```

- Business rules sit in rule sets per country (`payment-IN`, `payment-default`), never in mappings.

## 5. Transformation engine (single pod)

Pipeline, all in-process:

```
GMS in → Route → Read → Normalize → Rules → Render → Validate → GMS out
```

| Step | Does |
|---|---|
| Route | Routing table picks rule set, target format and target queue |
| Read | XML, JSON, CSV or MT reader |
| Normalize | Mapping sheet to an in-memory model |
| Rules | Enrichment, validation, country overrides |
| Render | Target format via mapping sheet and template |
| Validate | Target XSD or JSON schema |

Routing table:

```
interface,country,srcMsgType,srcVersion,rules,tgtMsgType,tgtVersion,tgtQueue
SYSA_TO_SYSB_PAYMENT,IN,pain.001,06,payment-IN,pain.001,09,GMS.SYSB.OUT
SYSA_TO_SYSB_PAYMENT,IN,pain.001,09,payment-IN,pain.001,09,GMS.SYSB.OUT
SYSA_TO_SYSB_PAYMENT,*,pain.001,12,payment-default,pain.001,12,GMS.SYSB.OUT
SYSC_TO_SYSB_PAYMENT,IN,PaymentAPI,v2,payment-IN,pain.001,09,GMS.SYSB.OUT
SYSB_TO_SYSA_STATUS,*,pain.002,10,status-default,pain.002,10,GMS.SYSA.OUT
```

## 6. Project structure

```
middleware-integration/
├── README.md
├── env/                    dev / uat / prod properties
├── deploy/                 deployment and shared-variable scripts, Kubernetes manifests
├── common/                 GMS schema and library, logging client, error handling (built into images)
├── adapters/               one project per end system
│   └── sysa-adapter/
│       ├── inward/  outward/
│       ├── security/  proprietary/  config/
│       └── test/input  test/expected
├── transformations/        one project = the transformation-engine pod
│   ├── engine/             readers, normalizer, renderer, rules runner
│   ├── mappings/inbound/   pain.001/ pain.002/ PaymentAPI/ BulkCSV/ MT103/
│   ├── mappings/outbound/  pain.001/ pacs.008/ MT103/
│   ├── rules/              payment-default/ payment-IN/ status-default/
│   ├── schemas/            target XSDs and JSON schemas
│   └── routing/            routing-table.csv
├── standards/              single copy of ISO 20022, MT and JSON schemas
└── docs/
```

Rules:

1. Only adapters know end systems; only the transformation engine knows mappings.
2. Components talk only through GMS on the broker.
3. `InterfaceId` is the same in the GMS header, the routing table and the interface catalog.
4. Every project has `test/input` and `test/expected` for regression tests.
5. No secrets in the repository; config holds key aliases only.

## 7. Deployment

```
SystemA ⇄ [sysa-adapter] ⇄ Broker ⇄ [transformation-engine] ⇄ Broker ⇄ [sysb-adapter] ⇄ SystemB
               │                          │                                  │
               └────────────── MW.AUDIT.EVENTS ─────────────────────────────┘
                                          ↓
                                 [logging-service] → Elastic / DB
```

| Pod | One per | Holds |
|---|---|---|
| Adapter | End system | Transport, keys (own Kubernetes Secret), wire handling |
| transformation-engine | Single deployment, 3+ replicas | Mappings, rules, routing table, target schemas |
| logging-service | Shared | Audit consumer, masking, storage |

- Pods never call each other directly; every hop is a GMS message on MQ or Kafka.
- The common library is built into every image; only logging runs as its own pod.
- A NetworkPolicy keeps the transformation and logging pods internal.
- Adapters scale on queue depth (for example KEDA), the engine on CPU.
- One namespace per environment, with Helm or Kustomize values for queues, replicas and secrets.

See `deploy/k8s-deployment-sample.yaml`.

## 8. Change impact

| Change | What is redeployed |
|---|---|
| New version, country or message type | transformation-engine |
| Mapping fix | transformation-engine |
| New channel or security for a system | That adapter only |
| New end system | New adapter + routing rows |
| Logging change | logging-service only |

Trade-off: every mapping change redeploys the single engine. Rolling updates with three or more
replicas avoid downtime, and per-mapping regression tests stop one country's fix from breaking another.

## 9. Next steps

- Helm chart with one reusable adapter template, so a new end system is a new values file.
- Build the transformation engine's outbound renderers (pain.001 v09, pacs.008, MT103).
- MT reader that turns an MT message into a tag map for the mapping sheet.
- Interface catalog and property dictionary under `docs/`.
