[Русский](../../../rfc/SUI-RFC-0001.ru.md) · [English](SUI-RFC-0001.ru.md) · [简体中文](../../zh-Hans/rfc/SUI-RFC-0001.ru.md) · [العربية](../../ar/rfc/SUI-RFC-0001.ru.md) · [Español](../../es/rfc/SUI-RFC-0001.ru.md) · [Português](../../pt-BR/rfc/SUI-RFC-0001.ru.md) · [Français](../../fr/rfc/SUI-RFC-0001.ru.md)

# SUI-RFC-0001
## Definition of the open protocol of personal sovereignty

**SUI — Open Personal Sovereignty Protocol**

- Status: Draft
- Version: 0.1
- Date: 2026-11-18
- Category: Foundational / Normative
- Original language: Russian
- Basis: SUI Manifesto v0.1

---

# 0. Preamble

A person is not obliged to serve the world.

A person today interacts with a vast number of social, economic, governmental, technological and other systems.

Most of these systems independently define the rules, interfaces and procedures for interaction.

As a result, a person is forced to spend a significant part of their life maintaining relationships with institutions and tools that were originally meant to serve their interests.

**SUI proposes an inversion of this model.**

The person does not adapt to the interfaces of the world.

The world interacts with the person through the infrastructure of representation they have chosen.

SUI defines open rules through which a person can express their will, delegate authority, protect their interests, interact with other participants in the world and control the results of such interaction.

SUI is not an application, a commercial service, artificial intelligence, an operating system or an organization.

SUI is an open protocol for personal sovereignty.

Its purpose is to enable the creation of independent, interoperable, reproducible systems that act according to the person's will and in their interests.

# 1. Scope

## 1.1. Subject of the protocol

SUI defines a basic model of relationships between:

1. A person.
2. Their trusted infrastructure of representation.
3. Delegated representatives.
4. Other people and their representatives.
5. Organizations, institutions and systems in the surrounding world.

The protocol establishes general principles for:

- expressing a person's will;
- establishing and verifying authority;
- delegation and revocation of authority;
- representation of interests;
- initiating and coordinating actions;
- protecting attention, data and resources;
- recording and verifying results;
- independence and interoperability of implementations;
- resolving conflicts between participants' interests.

## 1.2. Limits of applicability

SUI is not limited to the digital environment.

Representation may concern a person's relationships with any participants in the world, including physical interaction, economic activity, personal relationships, organizational procedures and public institutions.

The protocol describes rules of representation; it does not guarantee that every interaction can be automated.

Some actions require the person's personal participation, a special legal status for the representative or the completion of mandatory procedures.

SUI MUST take such limitations into account and MUST NOT present technical delegation as automatically creating legal authority.

SUI does not override the rights of other people, mandatory legal rules or a person's responsibility for actions that legally remain their own.

# 2. Fundamental principles

## 2.1. Principle of human primacy

The person is the original subject in whose interests a personal SUI instance is created.

No SUI implementation should treat the person as a resource for exploitation, an object of hidden monetization or a means of achieving the operator's independent commercial objectives.

**The person is the principal. SUI is the representative.**

## 2.2. Principle of delegated authority

SUI receives its authority from the person.

The protocol permits the broadest possible delegation of authority, including autonomous decision-making, management of resources and representation in relationships with the outside world.

The scope of delegation is determined by the person.

However, delegation does not extinguish the person's original right to modify or terminate it within the limits of applicable law and obligations already incurred.

## 2.3. Principle of no mandatory intermediary

SUI should not require a single central operator to exist.

No organization should have the exclusive technical right to authorize the creation, operation or development of compatible instances.

## 2.4. Principle of voluntary participation

The person decides for themselves whether to use SUI, which relationships to delegate, which implementation to trust and how extensively to automate their life.

Discontinuing use of SUI should not eliminate the ability to obtain data and documents belonging to the person.

## 2.5. Principle of minimizing interference

The success of SUI is not measured by the time a person spends interacting with the system.

All else being equal, SUI SHOULD prefer scenarios that free up the person's attention and time without reducing the quality of execution of their will.

## 2.6. Principle of verifiability

Every action taken on behalf of a person should have a verifiable basis in the authority granted.

The results of significant actions should be capable of being substantiated.

Verifiability does not require public disclosure: evidence may be stored locally and disclosed only to the extent necessary.

# 3. Normative terminology

The following meanings apply in normative sections:

- **MUST** — a mandatory requirement for compliance with the protocol.
- **MUST NOT** — a mandatory prohibition.
- **SHOULD** — a recommended requirement, deviation from which requires an explanation.
- **MAY** — a permissible optional provision.

While the document has Draft status, these requirements define a proposed model of interoperability and are not an approved international standard.

# 4. Basic protocol entities

## 4.1. Human — Person

The natural person whose interests are represented by a personal SUI instance.

The person is the original source of authority within their own infrastructure of representation.

The person is not required to have technical expertise, know how agents are structured or understand internal interaction protocols.

An implementation MUST enable the expression of will in a form accessible to the person.

The presence of a technical interface is not a prerequisite for human participation.

## 4.2. Principal — Principal

The subject on whose behalf and in whose interests a representative acts.

In the personal SUI model, the person is the original principal.

For corporate and collective scenarios, derivative models of principals may exist, defined by separate specifications.

They MUST NOT supplant the person's fundamental status in their personal SUI.

## 4.3. SUI Instance — SUI Instance

An independent implementation of the infrastructure for representing a specific person.

An instance MAY consist of multiple software components, physical devices, human representatives and distributed services.

An instance MUST preserve the properties defined by the protocol regardless of the technological platform used.

An instance is not required to be continuously connected to a network.

## 4.4. Trusted Interface — Trusted Interface

A person's chosen way of interacting with their SUI.

It may include speech, text, a graphical interface, physical controls, specialised devices or a human intermediary.

A trusted interface is a logical boundary of the relationship, and is not necessarily a single application.

Different interfaces MAY provide access to the same personal instance.

They all MUST comply with the common rules governing authority.

## 4.5. Intent — Intent

An expression of a person's desired state, result or direction of action.

Example:

“I don't want this service to keep charging me.”

An intent does not necessarily specify a technical means of execution.

SUI MAY independently choose how to achieve the result within the scope of its authority.

An intent alone is not always sufficient authorisation for every action that contributes to achieving the goal.

## 4.6. Will — Will

A consciously expressed decision by a person that is relevant to determining SUI's goals, rules or authority.

Will may be expressed directly or through previously established policies.

SUI MUST distinguish between reliably expressed will, presumed preferences and representatives' own inferences.

**A system's assumption about what a person wants is not equivalent to that person's consent.**

## 4.7. Authority — Authority

A specified right of a representative to act on behalf of the principal within a defined scope.

An authority must contain or allow the unambiguous determination of:

- the source;
- the recipient;
- permitted actions;
- applicable restrictions;
- conditions of effect;
- the period of validity, if specified;
- the method of termination;
- the method of authentication.

Unlimited authority must not arise accidentally or as a result of an ambiguous user action.

## 4.8. Delegation — Delegation

The procedure for granting a representative specified authority.

Delegation MAY have multiple levels.

Each subsequent level MUST remain within the authority permitted by the preceding level.

A representative MUST NOT independently expand the scope of the authority received.

## 4.9. Representative — Representative

A person, software component, agent or organisation acting within the scope of delegated authority.

A representative may be:

- software-based;
- human;
- organisational;
- hybrid.

SUI does not assume that every representative is necessarily an AI agent.

## 4.10. Action — Action

An operation performed by a representative to realise an intent or carry out an instruction.

An action may have informational, property-related, legal, physical or social consequences.

Every action MUST have a basis in valid authority.

## 4.11. Consent — Consent

A person's reliably expressed authorisation for a specific action or class of actions.

Consent may be given in advance in the form of a policy.

Silence MUST NOT automatically be interpreted as consent unless otherwise established by a permissible procedure explicitly accepted by the person and consistent with applicable law.

Consent must be distinguishable from a notification, a recommendation and an assumption.

## 4.12. Policy — Policy

A set of rules defining the permitted behaviour of a SUI instance and its representatives.

A policy MAY define:

- boundaries of autonomy;
- spending limits;
- permitted types of interactions;
- conditions for disclosure of information;
- the need for confirmation;
- priorities among interests;
- acceptable levels of risk;
- conditions for consulting the person.

Policies MUST have an identifiable source of authority.

In the event of conflicts, an established conflict resolution procedure MUST be applied, rather than an arbitrary decision by an agent.

## 4.13. Evidence — Evidence

Information that makes it possible to verify the basis, content or result of an action.

Evidence may include records of authority, confirmations of operations, documents, messages, signatures, receipts and other verifiable information.

The format of evidence is defined by separate specifications.

## 4.14. Revocation — Revocation of Authority

The procedure for terminating a previously granted right of representation.

An implementation MUST provide for the revocation of delegated authority.

Revocation MUST block new actions that require the terminated authority after it has taken effect in the relevant area of execution.

Revocation does not guarantee the automatic cancellation of operations already performed, obligations already incurred or actions by external organisations.

These cases require separate resolution.

## 4.15. External Party — External Party

Any entity or system that interacts with a person through their representatives.

An external party may be a person, an organisation, a government institution, a software system or another SUI instance.

The mere existence of an external party does not grant it authority to control a person's personal SUI.

# 5. Representation Model

## 5.1. Initial Model

In a personal SUI configuration:

**Person → Will → Authority → Representatives → Actions → Results.**

Feedback:

**Results → Verification → Person or their authorised representatives.**

### ARCH-001 · Formal model of authority

```mermaid
flowchart TB
    H["HUMAN / PRINCIPAL<br/>Person — source of authority"]
    W["WILL / INTENT<br/>Will and intentions"]
    P["AUTHORITY / POLICY<br/>Authority and limitations"]
    R["REPRESENTATIVES<br/>Agents and other representatives"]
    A["ACTION<br/>Permitted actions in the outside world"]
    E["RESULT / EVIDENCE<br/>Result and its confirmation"]
    H --> W
    W --> P
    P --> R
    R --> A
    A --> E
    E -.->|"Verification and feedback"| H
    H -.->|"Changing rules and revocation of authority"| P
```

Will and intent, authority and execution are distinct. The arrows show relationships between entities and do not imply that intent is automatically converted into permission. The result is returned to the control loop; the person retains the right to change the rules and end delegation. This diagram reflects the RFC model, not a chosen technology.

This model does not require the person to participate directly in every action.

The degree of autonomy is determined by the delegated authority and established policies.

## 5.2. Separation of intent and execution

A person MAY formulate a goal without defining the mechanism for achieving it.

Representatives MAY choose suitable methods of execution.

However, the method of execution MUST comply with existing authority and limitations.

The technical ability to perform an action is not sufficient grounds for performing it.

## 5.3. Control of autonomous execution

An implementation MAY use autonomous agents, groups of agents and multi-stage coordination.

Agreement among several agents alone does not replace the person's authority.

The presence of several models or representatives does not prove that their decision is correct.

Execution mechanisms MUST make it possible to verify whether actions are permitted independently of arbitrary claims by those carrying them out.

# 6. Relations with the outside world

## 6.1. Principle of representation

An external party SHOULD be able to interact with a person through a representative chosen by that person, if the relevant form of representation is permitted.

SUI SHOULD minimise the need for the person to interact directly with external systems.

## 6.2. Incoming communications

SUI MAY receive proposals, demands, messages, requests and notifications from external parties.

The handling of incoming communications MUST take the person's policies into account.

An external party MUST NOT obtain authority to control a SUI instance solely by transmitting information.

## 6.3. Protection of attention

SUI SHOULD provide a way to filter optional interactions.

A service provider must not determine the priority of a communication to the person solely on the basis of its own commercial interest.

Mandatory notifications and demands with legal consequences must be handled with regard to applicable law and the person's interests.

## 6.4. Mutual representation

Two people MAY interact through their own SUI instances.

Neither instance has power over the other merely because it represents its owner.

Relations between instances are based on mutual recognition of agreed authority, voluntary agreements and applicable rules.

## 6.5. Conflict of interests

The interests of different people may conflict with one another.

SUI does not guarantee that every person will get everything they want.

The protocol MUST NOT consider the interests of one principal to automatically override the rights of another.

Mechanisms for coordination, arbitration and conflict resolution are defined in separate specifications.

# 7. Sovereignty and independence

## 7.1. Implementation independence

SUI MUST NOT require the use of a single software product, a mandatory cloud provider or a specific AI model to comply with the basic protocol.

## 7.2. Openness of specifications

Normative SUI specifications MUST be publicly available and suitable for independent implementation.

The terms of distribution must permit independent study and implementation of the protocol.

The specific licence is determined by a separate project decision.

## 7.3. Portability

Compatible implementations SHOULD support the transfer of data, policies and evidence of authority between independent instances.

Transfer formats must be open.

## 7.4. No mandatory global infrastructure

SUI MUST NOT require the existence of a single global registry, blockchain, identity centre or coordination server.

Individual implementations MAY use such mechanisms provided that they do not become a prerequisite for the protocol's existence.

## 7.5. Continued existence

The cessation of work by the original development team MUST NOT deprive independent implementations of the technical ability to continue operating.

The protocol SHOULD be designed with a long lifecycle and the possibility of independent development in mind.

# 8. Security and responsibility

## 8.1. Basic threat model

SUI considers at least the following classes of threats:

- compromise of representatives;
- substitution of intentions and authority;
- misinterpretation of a person's will;
- unauthorised actions;
- excessive delegation;
- hidden influence by external parties;
- leakage of personal information;
- dependence on external operators;
- loss of the ability to revoke authority;
- bad-faith conduct by participants;
- errors in autonomous decision-making.

## 8.2. Limitation of authority

Representatives MUST act within the limits of the authority granted to them.

Commands originating from external documents, messages, web pages or other untrusted sources MUST NOT be treated as authority from the principal.

## 8.3. Responsibility

The technical execution of an action by an agent does not eliminate the need to determine responsibility for the consequences.

Implementations SHOULD make it possible to establish:

- who granted the authority;
- who initiated the action;
- who made the decision;
- who performed the operation;
- what result was obtained.

Legal liability is determined by applicable law, contracts and the circumstances of the particular case.

## 8.4. Protection from SUI itself

An implementation MUST provide a mechanism for stopping autonomous execution that does not depend on the consent of the agent whose authority is being terminated.

The security of this mechanism must not depend solely on an AI model's promises to carry out a stop command.

# 9. Protocol Conformance

SUI permits multiple independent implementations.

An implementation does not become conformant solely by using the SUI name or publishing its source code.

Conformance is determined by meeting the normative requirements of approved specifications.

Because this RFC has Draft status, a formal conformance certification procedure has not yet been defined.

Until one is established, developers MAY state that their implementation is based on SUI principles, but should not claim to have passed a non-existent official certification.

# 10. What SUI Is Not

SUI is not:

1. A mandatory universal operating system.
2. The sole AI assistant for all people.
3. A centralised platform for managing a person.
4. A commercial subscription as a mandatory form of participation.
5. A means of automatic release from legal obligations.
6. A mechanism for giving one person power over others.
7. An organisation with a monopoly on representation.
8. A mandatory replacement for direct human relationships.
9. An independent source of legal authority.
10. A guarantee of absolute security, infallibility or independence from the physical conditions of the world.

# 11. Open Questions

This RFC does not make final decisions on the following questions:

**OQ-001. Principal identity.** How can it be verified that authority comes from a particular person without creating a centralised identification system?

**OQ-002. Scope of delegation.** What forms of the broadest possible delegation are permissible, and how can they be expressed unambiguously?

**OQ-003. Verification of will.** How can an informed decision be distinguished from error, coercion, manipulation or inaccurate interpretation?

**OQ-004. Revocation of authority.** How can delegation be terminated in autonomous and temporarily unavailable systems?

**OQ-005. Evidence.** How can verifiable evidence of actions be created without creating a system of total surveillance?

**OQ-006. Conflicts.** How can the actions of independent SUI instances be coordinated when the interests of principals are incompatible?

**OQ-007. Representation in the physical world.** How can human representatives and physical actions be integrated into a common model of authority?

**OQ-008. Legal compatibility.** How can representation mechanisms be adapted to different legal systems?

**OQ-009. Resilience to dependency.** How can the emergence of irreplaceable infrastructure components be identified and prevented?

**OQ-010. Implementation conformance.** How can a minimum verifiable set of requirements for a SUI-compatible implementation be defined?

**OQ-011. Errors by representatives.** How can responsibility be allocated and recovery ensured after wrongful or erroneous actions?

**OQ-012. Accessibility.** How can personal sovereignty be made practically attainable for people without technical expertise or substantial financial resources?

# 12. Further Development of the Standard

This RFC establishes the initial conceptual framework of SUI.

Subsequent documents should separately define:

- a declaration of human rights in SUI;
- a model of identity and authority;
- a delegation protocol;
- a protocol for revocation of authority;
- a model for interaction between independent instances;
- an evidence mechanism;
- a security model;
- portability formats;
- conformance criteria;
- principles for governing the development of the open standard.

None of these documents should assume the mandatory existence of a particular AI model, agent framework or commercial operator.

---

# Final Provision

SUI does not exist to control a person.

SUI exists so that a person can manage their own relationships with the world without being obliged to personally perform every operation necessary to do so.

A person can delegate almost all daily activity to the system.

They can retain every decision for themselves.

They can change the arrangement they have chosen.

They can stop using the system.

**The person determines the degree of delegation. The source of authority remains with the person.**

SUI does not require the world to recognise its philosophy.

It offers an open, reproducible way to act in accordance with it.

**SUI — A person is not obliged to serve the world.**

*Sui juris. In one's own right.*
