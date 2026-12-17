# GenericMsg

Generic Message Structure (GMS) v2.0 for middleware integration between end systems.
Each GMS message carries the original message unchanged (pain, pacs, camt, SWIFT MT, JSON, CSV, free text)
along with routing, security, dynamic properties and audit details.

```
System A ⇄ sysa-adapter ⇄ GMS ⇄ transformation-engine ⇄ GMS ⇄ sysb-adapter ⇄ System B
           (no mapping)          (all mapping logic)          (no mapping)
```

## Contents

| Path | What it is |
|---|---|
| `schema/GenericMessage.xsd` | GMS v2.0 schema |
| `samples/` | Five GMS messages: pain.001.001.06 in, pain.001.001.09 out, MT103, JSON over HTTP, CSV over SFTP |
| `deploy/k8s-deployment-sample.yaml` | Kubernetes sample: adapter, transformation-engine, logging-service pods, routing table |
| `docs/Generic_Message_Architecture.pptx` | Five-point architecture deck |
| [`docs/OPENSPEC_CONTEXT_PROMPT.md`](docs/OPENSPEC_CONTEXT_PROMPT.md) | Prompt for OpenCode + OpenSpec that fills `openspec/config.yaml` for a Spring Boot + Apache Camel implementation |
| [`docs/DESIGN.md`](docs/DESIGN.md) | Design notes: requirements, GMS evolution, version and country handling, transformation engine, project structure, deployment, change impact |

For the full design and the reasons behind each decision, read [docs/DESIGN.md](docs/DESIGN.md).

## GMS structure

```
GenericMessage (version="2.0")
├── Header       MessageId, CorrelationId, ParentMessageId, Direction, FlowStage,
│                InterfaceId, Country, BusinessDomain, Source, Target, Priority
├── Transport    Protocol, Method, Uri, FileName, Headers (optional)
├── Payload
│   ├── Format   Family, MessageType, Version, SchemaRef, MediaType, Charset, Delimiter
│   └── Content  Xml | Text (CDATA) | Binary (Base64) | Reference
├── Processing   RouteId, SourceFormat, TargetFormat, RuleSet, MappingVersion (set by engine)
├── Security     Encrypted, Signed, SignatureStatus, KeyAlias
├── Properties   Property name / type / scope / sensitive = value
├── Attachments
├── Status       Code, Errors
└── Audit        Step seq / component / action / timestamp
```

## Validate

```
xmllint --noout --schema schema/GenericMessage.xsd samples/*.xml
```
