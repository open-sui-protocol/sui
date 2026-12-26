[Русский](../../../docs/documentation-rules.md) · [English](documentation-rules.md) · [简体中文](../../zh-Hans/docs/documentation-rules.md) · [العربية](../../ar/docs/documentation-rules.md) · [Español](../../es/docs/documentation-rules.md) · [Português](../../pt-BR/docs/documentation-rules.md) · [Français](../../fr/docs/documentation-rules.md)

# Documentation guidelines

Documentation is the working foundation of SUI and a guide for future decisions. The primary format is Markdown; diagrams are written in Mermaid alongside explanatory text. The language of the main documents is Russian. When translations are introduced, the source edition and translation status must be stated explicitly.

## Status of statements

Every substantive text distinguishes between a **principle**, a **proposal**, a **hypothesis**, an **open question** and an **accepted decision**. The absence of objections does not turn a proposal into a decision. Technologies, protocols, providers, the licence and timelines are not declared selected without a documented decision.

## How to change documents

1. Explain which freedom of the person the change affects and why it is needed.
2. Identify the affected documents and update the links, diagram and list of open questions.
3. For an architectural choice, document an ADR: context, options, decision, consequences and status.
4. Distinguish facts and quotations from the original discussion from new wording and interpretation.
5. Preserve the history of significant changes; do not rewrite past decisions retroactively without noting their revision.

Documents must be understandable to a person without knowledge of the proposed implementation. Every diagram has a text explanation, and every abbreviation is expanded on first use. Links use relative paths within the repository.

## Source of truth

The history of the GitLab repository on the `main` branch is the source of current documents. The statuses Draft, proposed and accepted each retain their own meaning; a commit does not constitute approval of a standard. The local folder is a working copy: before starting work, changes must be fetched from GitLab, and completed changes must be sent there and the commits checked for a match. Unsaved local edits are not considered the published state of the project.

The original [manifesto v0.1](../manifesto/MANIFESTO.ru.md) is preserved without editorial changes. New editions are discussed separately. For the ARCH-001 diagram, the editable source is the [Mermaid file](../architecture/diagrams/ARCH-001.mmd); the images provided serve as a visual reference, not a replacement for the text source. PDFs and websites, if created, will be derived from the documents in Git.

## Protocol and implementations

The general requirements of SUI describe relationships and authority. The technical choices of a particular implementation do not automatically become protocol requirements. Distinguish will, intention, consent, authority, action and evidence according to Draft RFC-0001.

An RFC Draft contains proposed norms. An ADR records a specific, explicitly accepted decision. A white paper explains the idea; it does not override normative requirements. For every change to an RFC, specify the version, status and basis. The original provided is stored separately from the edition containing the diagram.
