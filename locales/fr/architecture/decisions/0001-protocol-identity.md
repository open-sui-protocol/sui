[Русский](../../../../architecture/decisions/0001-protocol-identity.md) · [English](../../../en/architecture/decisions/0001-protocol-identity.md) · [简体中文](../../../zh-Hans/architecture/decisions/0001-protocol-identity.md) · [العربية](../../../ar/architecture/decisions/0001-protocol-identity.md) · [Español](../../../es/architecture/decisions/0001-protocol-identity.md) · [Português](../../../pt-BR/architecture/decisions/0001-protocol-identity.md) · [Français](0001-protocol-identity.md)

# ADR-0001: SUI comme protocole ouvert de souveraineté personnelle

- **Statut :** accepté
- **Date :** 2026-11-18
- **Fondement :** indication directe de l’auteur du projet lors de la séance de travail du 18 novembre 2026 ; SUI-RFC-0001 fourni.

## Contexte

Les premiers documents décrivaient SUI comme une infrastructure de représentation. Cette formulation risquait de confondre le protocole lui-même avec l’une de ses implémentations. Pour permettre une reproduction indépendante, il faut définir explicitement l’objet du projet.

## Décision

SUI est l’Open Personal Sovereignty Protocol, un protocole ouvert de souveraineté personnelle. Il décrit la source des pouvoirs, l’expression de la volonté, la délégation, le consentement, la vérification de l’exécution et la révocation. Son objet est constitué des relations de la personne avec le monde entier.

SUI n’est pas un produit logiciel et n’appartient pas à une implémentation particulière. L’IA n’est pas une condition obligatoire. Paperclip, une LLM, un opérateur et la future infrastructure du projet ne définissent pas SUI. Des implémentations personnelles, collectives, commerciales, locales et autres sont possibles. Il doit être possible de créer une implémentation compatible sans l’autorisation des auteurs initiaux.

## Conséquences

Les documents distinguent le protocole, l’implémentation et l’instance personnelle. Les exigences de compatibilité sont formulées au moyen des propriétés des relations et des pouvoirs. Les choix technologiques concernent une implémentation particulière, sauf justification distincte d’une exigence générale.

Le texte intégral de RFC-0001 reste au statut Draft : cette décision adopte la définition et l’indépendance du protocole, et non tous les futurs mécanismes techniques. La licence n’a pas encore été choisie ; l’ouverture des spécifications et les conditions d’une implémentation indépendante doivent être garanties avant la publication. Le manifeste v0.1 est conservé comme texte historique d’origine.

## Vérification

Une exigence générale proposée doit pouvoir être expliquée sans imposer une LLM, une plateforme ou un opérateur central. Le recours à des représentants humains doit être permis. Les critères de compatibilité et les modèles collectifs de mandants sont élaborés séparément.

## Note historique sur la licence

La phrase « La licence n’a pas encore été choisie » ci-dessus reflète la situation au 18 novembre 2026. La première version a été publiée sous CC BY 4.0 ; depuis v0.1.1-draft, la [politique MITNC-1.0](../../LICENSING.md) s’applique, les droits précédemment accordés étant préservés. La définition du protocole et les principes architecturaux de cet ADR sont maintenus.
