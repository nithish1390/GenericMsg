# OpenSpec context prompt (Spring Boot + Apache Camel)

Paste the text below into the OpenCode chat after `openspec init`, with `docs/DESIGN.md` and
`docs/GenericMessage.xsd` copied into the project. It fills `openspec/config.yaml` with the
project context and rules.

```
Read docs/DESIGN.md and docs/GenericMessage.xsd.
Then update openspec/config.yaml: fill the "context:" field with a concise
project description (max 40 lines) covering:

- Purpose: middleware integration between multiple end systems
- Formats: ISO 20022 pain/pacs/camt, SWIFT MT, JSON, CSV, XML, free text
- Country/version rule: India uses pain.001.001.06 and .09, other countries .12;
  same applies to all message types
- Flow: source adapter -> Generic Message (GMS v2.0, original message in payload)
  -> single transformation-engine pod (all mapping) -> target adapter
- Adapters: transport, encryption/decryption, signatures, wrap in GMS, no mapping
- Deployment: each adapter, transformation-engine and logging-service is a
  separate Spring Boot app in its own Kubernetes pod; pods communicate only via
  MQ/Kafka using GMS
- Goal: onboarding a new version, country, message type or channel must need
  minimal mapping change

- Tech stack:
  - Java 21, Spring Boot 3.x, Apache Camel 4.x (camel-spring-boot starters), Maven
    multi-module build
  - Modules: gms-common (JAXB classes generated from GenericMessage.xsd,
    GMS builder/parser, audit client), one module per adapter (sysa-adapter,
    sysb-adapter ...), transformation-engine, logging-service
  - Transport: camel-jms (IBM MQ) and/or camel-kafka for GMS queues;
    camel-platform-http or camel-rest for HTTP/JSON; camel-sftp and camel-file
    for files
  - Security in adapters only: camel-xmlsecurity (XML signatures), camel-crypto
    or camel-pgp (encryption); keys from Kubernetes Secrets
  - Transformation-engine: one Camel route per pipeline step (route, read,
    map, rules, render, validate); routing table drives a dynamic endpoint
    (toD / recipientList) and picks the mapping; ISO 20022 mapping with
    camel-xslt-saxon (one XSLT per source/target version); JSON with
    camel-jackson; CSV with camel-bindy or camel-csv; SWIFT MT with Prowide
    (pw-swift-core); target validation with camel-validator (XSD) and
    camel-json-validator
  - Logging: audit events sent asynchronously to a Kafka topic, consumed by
    logging-service; Micrometer metrics and Spring Boot Actuator health probes
  - Tests: CamelSpringBootTest with test/input and test/expected files per
    mapping

Also add a "rules:" section with:
- Every spec must reference the InterfaceId and the message type and version
- No mapping or transformation logic outside transformation-engine; adapters
  only do transport, security and GMS wrapping
- Adapters must keep the original message unchanged in the GMS payload
- One Camel route per responsibility, with a meaningful routeId
- Use the GMS JAXB classes from gms-common; never build GMS by string
  concatenation
- New version or country means new XSLT and routing table rows, not Java code
  changes
- Every new mapping needs regression tests with sample input and expected output
- Configuration in application.yml and Kubernetes ConfigMaps; no secrets in the
  repo, only key aliases
- Errors go to a dead-letter queue with GMS Status and Errors filled in

Show me the final config.yaml before saving.
```
