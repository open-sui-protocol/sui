[Русский](../../../whitepaper/WHITEPAPER.ru.md) · [English](WHITEPAPER.ru.md) · [简体中文](../../zh-Hans/whitepaper/WHITEPAPER.ru.md) · [العربية](../../ar/whitepaper/WHITEPAPER.ru.md) · [Español](../../es/whitepaper/WHITEPAPER.ru.md) · [Português](../../pt-BR/whitepaper/WHITEPAPER.ru.md) · [Français](../../fr/whitepaper/WHITEPAPER.ru.md)

# SUI: An Open Protocol for Personal Sovereignty

**Conceptual white paper · draft v0.2 · 18 November 2026**

> This document explains the problem SUI addresses, how authority is intended to be distributed, and what remains to be tested. It builds on the [SUI manifesto v0.1](../manifesto/MANIFESTO.ru.md) without replacing it. The scenarios and model of entrusting tasks described are proposals for discussion, not a specification of a working system, a legal opinion or adopted technical decisions.

The basis for the current definition is [ADR-0001](../architecture/decisions/0001-protocol-identity.md). [SUI-RFC-0001](../rfc/SUI-RFC-0001.ru.md) introduces the conceptual framework and proposed normative requirements; its status is Draft.

SUI describes relationships and authority independently of technology. AI, Paperclip, a particular LLM, an operator or our infrastructure are not prerequisites. An implementation may include human representatives, organisations and software. In the situations described below, actions are performed by representatives and protocol implementations.

## 1. Thesis

A person lives in a world where even a simple action requires them to learn many interfaces created by others, follow organisations’ procedures, keep track of terms and conditions, and repeatedly prove their right to act in their own interests. The cost of this arrangement is time, attention and dependence on intermediaries.

SUI proposes a different starting point: **the person is the purpose and the source of authority; systems and representatives serve the goals they have chosen**. A person should be able to establish their own rules for interacting with the world and entrust part of the work to trusted infrastructure, while retaining the right to understand, limit, revoke and verify the task entrusted.

Here, “the world” means more than the internet. It includes banks and government institutions, employers and companies, services and communities, other people and the physical circumstances of everyday life. A digital interface can help in these relationships, but does not define their meaning.

## 2. The problem: asymmetry of attention and authority

Each external organisation optimises its own processes and offers the person its own path: an account portal, an app, a form, a notification, a queue, a contract. Each path may seem reasonable on its own. Together, they shift the work of aligning all these systems with the person’s life onto the person.

A person often has a formal right to choose, but bears a high practical cost in exercising it: understanding, comparing, declining, proving and appealing. Automation on the external party’s side increases the number of approaches and the speed at which demands are made; the person still has to respond manually. Even a helpful assistant can increase dependence if it controls access to data, hides the rules or begins to optimise engagement instead of serving its owner’s interests.

In the digital part of this problem, [W3C describes an asymmetry of automation](https://www.w3.org/TR/privacy-principles/): an organisation can automatically collect and process information, while a person must manually protect their interests. The [W3C ethical principles](https://www.w3.org/TR/ethical-web-principles/) separately place human dignity and autonomy at the centre of the web. These are useful related observations for SUI; the project’s vision encompasses the wider world.

SUI starts from a testable hypothesis: if a person has their own accountable infrastructure for representation, some unnecessary interactions can be eliminated or delegated without losing control. This hypothesis needs to be tested in real relationships, not taken on faith.

## 3. The proposed response

[ARCH-001](../architecture/diagrams/README.md) separates six entities: person → will and intentions → authority and limits → representatives → actions → result and confirmation. Verification of the result feeds back into the control loop, and the person retains the right to change the rules and end delegation.

An intention is not permission to use any means of achieving a goal. A representative’s assumption is not consent. The technical ability to act does not create authority. A representative may be a person, an organisation, a software component or a hybrid system.

A trusted interface is the means a person chooses for their relationships with representatives. It may include several channels and a human intermediary. The protocol does not require a single application or mandatory AI.

The previous context diagram is preserved in the diagram history. No diagram guarantees the automation of every interaction or the creation of legal authority.

## 4. The entrusted task as a central concept

The project’s key question is: **what exactly has the person authorised the representative to do on their behalf?** The words “consent” and “control” will be empty until this question can be answered for a specific situation.

It is proposed that each significant entrusted task be described through seven questions:

| Question | What needs to be established |
| --- | --- |
| Goal | What result does the person want? |
| Scope | Which relationships, data and actions does the task concern? |
| Limit | What is prohibited or requires a separate decision by the person? |
| Duration and revocation | When is the task in effect and how can it be ended? |
| Basis | What information and rules are used? |
| Accountability | How will the person learn about the action, result and error? |
| Other people | Whose rights and interests may be affected? |

This is a **framework for investigation**, not an agreed data format or a universal legal form. It is necessary to examine separately which tasks may be entrusted in different circumstances, how personal will is confirmed, what happens in a dispute and when the person must make the decision themselves.

## 5. Three situations for testing the idea

### An unwanted approach

A bank offers a person a new product. The person has defined in advance which offers they want to see. In the proposed model, an SUI implementation can check the approach and avoid distracting the person if the offer does not comply with these rules. The person should also have access to a history of filtered approaches and be able to change the rule. This tests freedom of attention, transparency of filtering and the absence of a hidden commercial interest on SUI’s part.

### A mandatory requirement

A government authority or another party makes a demand that cannot simply be ignored. An SUI implementation can help check the source, deadline, content and available response options. If the matter requires a personal decision or cannot legally be delegated, the representative refers it to the person. This tests the limits of representation: the system must not present convenient silence as lawful fulfilment of an obligation.

### An everyday task in the physical world

A person wants to organise home repairs or a meeting with another person without spending time corresponding with a dozen services and coordinating schedules. An SUI implementation can help compare offers and make arrangements within the scope of the entrusted task. An arrangement affecting money, safety, access to a home or another person’s freedom requires separately defined limits. This example shows why SUI cannot be reduced to the “digital world”.

These situations do not prove that SUI is feasible. They provide material for testing where the useful boundary of automation lies and where a person’s participation is required.

## 6. Criteria for evaluating decisions

Every proposal for SUI should answer a question from the original discussion: **what freedom does it provide to a person?** The following criteria are proposed for conceptual comparison:

- **Life freed up:** does it reduce the unnecessary time and attention a person spends?
- **Preservation of will:** can a person understand, change and revoke an instruction?
- **Accountability:** are the grounds, actions, results and errors visible?
- **Independence:** can the developer, operator, model and infrastructure be replaced without loss of control?
- **Respect for others:** does it avoid turning one person’s freedom into coercion of or harm to another?
- **Reproducibility:** will a person or community be able to independently deploy and maintain an SUI implementation in the future?

Metrics and methods of measurement remain to be developed. Growth in the number of actions completed or time spent in the interface alone will not be sufficient evidence of success: the [manifesto](../manifesto/MANIFESTO.ru.md) proposes judging by the life freed up.

## 7. Openness, resilience and the limits of the promise

SUI is conceived as open and decentralised: with no mandatory central operator, cloud, model provider or irreplaceable author. The ability to reproduce it independently is important both for a person’s freedom and for the resilience of the idea.

Development takes place in a private GitLab. The terms for distributing the published edition are set out in the [licensing policy](../LICENSING.md) and [LICENSE](../../../LICENSE). Governance rules remain an open question. Until there is an implementation and a proven operating model, it cannot be claimed that the promised independence has already been achieved.

A separate limitation: SUI cannot eliminate a person’s obligations, the rights of others, conflicts of interest or errors in the world. Its task is to give a person stronger and more understandable representation without appropriating their will.

## 8. What must be resolved before the technical specification

1. Describe types of instructions and the limits of revocation using several real situations.
2. Clarify when an action affects another person’s rights and who is entitled to challenge it.
3. Analyse threats: abuse by a representative, substitution of a person’s will, information leaks, dependence on an operator and false confidence in the result.
4. Examine which actions can actually be delegated in different legal and social contexts.
5. Define the rules for developing the project and checking rights to future software code and dependencies in accordance with the [licensing policy](../LICENSING.md).
6. Only then compare technical options and record the choice in an ADR.

The list of detailed questions is in the [open questions register](../docs/open-questions.md). The next useful task is to take one real-life situation and trace it from the person’s will to the external result, noting every instruction, confirmation, risk, right of another person and possibility of revocation.

## 9. Status and invitation to discussion

This white paper is the first link between the manifesto and future research and decisions. The **starting points** here are drawn from the manifesto and the conceptual framework; the scenarios, questions about instructions and evaluation criteria are proposed for discussion. The definition of SUI as an open protocol was adopted in ADR-0001. Detailed RFC provisions remain Draft; this text does not select a stack, the legal status of the representative or governance mechanisms.

The aim of the discussion is not to make the document persuasive at any cost. It is to find out where the SUI idea gives a person real freedom, where it creates new dependencies and what needs to change before building the system.
