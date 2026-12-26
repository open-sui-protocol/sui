[Русский](../../../../architecture/diagrams/README.md) · [English](../../../en/architecture/diagrams/README.md) · [简体中文](../../../zh-Hans/architecture/diagrams/README.md) · [العربية](../../../ar/architecture/diagrams/README.md) · [Español](../../../es/architecture/diagrams/README.md) · [Português](../../../pt-BR/architecture/diagrams/README.md) · [Français](README.md)

# ARCH-001 · Modèle formel des pouvoirs

Le schéma fait partie de [SUI-RFC-0001, section 5.1](../../rfc/SUI-RFC-0001.ru.md). Le modèle a le statut Draft. [Source Mermaid](ARCH-001.mmd).

```mermaid
flowchart TB
    H["HUMAN / PRINCIPAL<br/>La personne est la source des pouvoirs"]
    W["WILL / INTENT<br/>Volonté et intentions"]
    P["AUTHORITY / POLICY<br/>Pouvoirs et limites"]
    R["REPRESENTATIVES<br/>Agents et autres représentants"]
    A["ACTION<br/>Actions autorisées dans le monde extérieur"]
    E["RESULT / EVIDENCE<br/>Résultat et sa confirmation"]
    H --> W
    W --> P
    P --> R
    R --> A
    A --> E
    E -.->|"Vérification et retour d’information"| H
    H -.->|"Modification des règles et révocation des pouvoirs"| P
```

L’intention, le pouvoir et l’action sont distincts. Les flèches ne confèrent pas automatiquement de pouvoirs : les actions sont limitées par la délégation en vigueur. La vérification du résultat boucle le cycle de contrôle ; la révocation n’entraîne pas l’annulation automatique des actions déjà accomplies.

Un représentant peut être une personne, une organisation, un composant logiciel ou une combinaison de ces formes. L’IA n’est pas obligatoire. Les moyens d’exprimer la volonté, de confirmer le consentement et de fournir des preuves ne sont pas liés à une seule plateforme.

## Sources et historique des schémas

- [Schéma contextuel précédent v0.1](ARCH-001-context-v0.1.mmd) : personne, interface de confiance, rôles des représentants, frontière et monde.

La désignation ARCH-001 dans le RFC actuel renvoie au modèle des pouvoirs. Le schéma précédent est conservé sous un nom distinct à des fins de traçabilité. Il illustre le contexte de la représentation ; ses blocs n’imposent aucune structure logicielle particulière.
