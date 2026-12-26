[Русский](../../../../architecture/diagrams/README.md) · [English](README.md) · [简体中文](../../../zh-Hans/architecture/diagrams/README.md) · [العربية](../../../ar/architecture/diagrams/README.md) · [Español](../../../es/architecture/diagrams/README.md) · [Português](../../../pt-BR/architecture/diagrams/README.md) · [Français](../../../fr/architecture/diagrams/README.md)

# ARCH-001 · Formal model of authority

The diagram is part of [SUI-RFC-0001, section 5.1](../../rfc/SUI-RFC-0001.ru.md). The model's status is Draft. [Mermaid source](ARCH-001.mmd).

```mermaid
flowchart TB
    H["HUMAN / PRINCIPAL<br/>Person — source of authority"]
    W["WILL / INTENT<br/>Will and intentions"]
    P["AUTHORITY / POLICY<br/>Authority and limitations"]
    R["REPRESENTATIVES<br/>Agents and other representatives"]
    A["ACTION<br/>Permitted actions in the external world"]
    E["RESULT / EVIDENCE<br/>Result and its confirmation"]
    H --> W
    W --> P
    P --> R
    R --> A
    A --> E
    E -.->|"Verification and feedback"| H
    H -.->|"Changing rules and revocation of authority"| P
```

Intention, authority and action are distinct. The arrows do not automatically grant authority: actions are limited by the delegation in effect. Verification of the result closes the control loop; revocation does not automatically undo actions already taken.

A representative may be a person, an organisation, a software component or a combination of these forms. AI is not required. Methods for expressing will, confirming consent and providing evidence are not tied to a single platform.

## Sources and history of the diagrams

- [Previous context diagram v0.1](ARCH-001-context-v0.1.mmd): person, trusted interface, representative roles, boundary and world.

The designation ARCH-001 in the current RFC refers to the authority model. The previous diagram is retained under a separate name for traceability. It illustrates the context of representation; its blocks do not require a specific software design.
