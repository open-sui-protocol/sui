[Русский](../../../../architecture/decisions/0001-protocol-identity.md) · [English](0001-protocol-identity.md) · [简体中文](../../../zh-Hans/architecture/decisions/0001-protocol-identity.md) · [العربية](../../../ar/architecture/decisions/0001-protocol-identity.md) · [Español](../../../es/architecture/decisions/0001-protocol-identity.md) · [Português](../../../pt-BR/architecture/decisions/0001-protocol-identity.md) · [Français](../../../fr/architecture/decisions/0001-protocol-identity.md)

# ADR-0001: SUI as an open protocol for personal sovereignty

- **Status:** accepted
- **Date:** 2026-11-18
- **Basis:** direct instruction from the project author in a working session on 18 November 2026; the supplied SUI-RFC-0001.

## Context

Early documents described SUI as an infrastructure for representation. This wording could conflate the protocol itself with a particular implementation. For independent reproduction, the project’s scope must be explicitly defined.

## Decision

SUI is the Open Personal Sovereignty Protocol, an open protocol for personal sovereignty. It describes the source of authority, the expression of will, delegation, consent, verification of execution and revocation. Its scope is the person’s relationships with the whole world.

SUI is not a software product and does not belong to any particular implementation. AI is not a prerequisite. Paperclip, an LLM, an operator and the project’s future infrastructure do not define SUI. Personal, collective, commercial, local and other implementations are possible. It must be possible to create a compatible implementation without permission from the original authors.

## Consequences

The documents distinguish between the protocol, an implementation and a personal instance. Compatibility requirements are formulated in terms of the properties of relationships and authority. Technological decisions belong to a particular implementation unless a general requirement is separately justified.

The full text of RFC-0001 remains Draft: this decision adopts the definition and independence of the protocol, not all future technical mechanisms. A licence has not yet been selected; the openness of the specifications and conditions for independent implementation must be ensured before public release. The v0.1 manifesto is preserved as the original historical text.

## Verification

A proposed general requirement must be explainable without choosing a mandatory LLM, platform or central operator. Human representatives must be allowed. Compatibility criteria and collective models of principals are being developed separately.

## Historical note on licensing

The phrase “A licence has not yet been selected” above reflects the situation as of 18 November 2026. The first release was adopted under CC BY 4.0; since v0.1.1-draft, the [MITNC-1.0 policy](../../LICENSING.md) has applied, preserving previously granted rights. The protocol definition and architectural principles of this ADR remain in effect.
