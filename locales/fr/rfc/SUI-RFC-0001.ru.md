[Русский](../../../rfc/SUI-RFC-0001.ru.md) · [English](../../en/rfc/SUI-RFC-0001.ru.md) · [简体中文](../../zh-Hans/rfc/SUI-RFC-0001.ru.md) · [العربية](../../ar/rfc/SUI-RFC-0001.ru.md) · [Español](../../es/rfc/SUI-RFC-0001.ru.md) · [Português](../../pt-BR/rfc/SUI-RFC-0001.ru.md) · [Français](SUI-RFC-0001.ru.md)

# SUI-RFC-0001
## Définition du protocole ouvert de souveraineté personnelle

**SUI — Open Personal Sovereignty Protocol**

- Statut : Draft
- Version : 0.1
- Date : 2026-11-18
- Catégorie : Foundational / Normative
- Langue originale : russe
- Fondement : SUI Manifesto v0.1

---

# 0. Préambule

La personne n’a pas à être au service du monde.

La personne moderne interagit avec un très grand nombre de systèmes sociaux, économiques, étatiques, technologiques et autres.

La plupart de ces systèmes définissent eux-mêmes les règles, les interfaces et les procédures d’interaction.

En conséquence, la personne est contrainte de consacrer une part importante de sa vie à entretenir ses relations avec des institutions et des outils qui, à l’origine, étaient censés servir ses intérêts.

**SUI propose une inversion de ce modèle.**

Ce n’est pas la personne qui s’adapte aux interfaces du monde.

Le monde interagit avec la personne par l’intermédiaire de l’infrastructure de représentation qu’elle a choisie.

SUI définit des règles ouvertes grâce auxquelles la personne peut exprimer sa volonté, déléguer des pouvoirs, protéger ses intérêts, interagir avec d’autres participants au monde et contrôler les résultats de ces interactions.

SUI n’est ni une application, ni un service commercial, ni une intelligence artificielle, ni un système d’exploitation, ni une organisation.

SUI est un protocole ouvert de souveraineté personnelle.

Son objectif est de rendre possible la création de systèmes indépendants, compatibles et reproductibles, qui agissent selon la volonté de la personne et dans ses intérêts.

# 1. Champ d’application

## 1.1. Objet du protocole

SUI définit un modèle de base des relations entre :

1. La personne.
2. Son infrastructure de représentation de confiance.
3. Les représentants auxquels des pouvoirs ont été délégués.
4. Les autres personnes et leurs représentants.
5. Les organisations, les institutions et les systèmes du monde extérieur.

Le protocole établit des principes communs pour :

- l’expression de la volonté de la personne ;
- l’établissement et la vérification des pouvoirs ;
- la délégation et la révocation des pouvoirs ;
- la représentation des intérêts ;
- l’initiative d’actions et la conclusion d’un accord sur celles-ci ;
- la protection de l’attention, des données et des ressources ;
- l’enregistrement et la vérification des résultats ;
- l’indépendance et la compatibilité des implémentations ;
- la résolution des contradictions entre les intérêts des participants.

## 1.2. Limites d’applicabilité

SUI ne se limite pas à l’environnement numérique.

La représentation peut porter sur les relations de la personne avec tous les acteurs du monde, notamment les interactions physiques, les activités économiques, les relations personnelles, les procédures organisationnelles et les institutions sociales.

Le protocole décrit les règles de représentation, mais ne garantit pas que toute interaction puisse être automatisée.

Certaines actions exigent la participation personnelle de la personne, un statut juridique particulier du représentant ou l’accomplissement de procédures obligatoires.

SUI MUST tenir compte de ces limites et MUST NOT présenter la délégation technique comme donnant automatiquement naissance à des pouvoirs juridiques.

SUI ne supprime ni les droits des autres personnes, ni les règles de droit impératives, ni la responsabilité de la personne pour les actes qui restent juridiquement les siens.

# 2. Dispositions fondamentales

## 2.1. Principe de primauté de la personne

La personne est le sujet initial dans l’intérêt duquel une instance personnelle de SUI est créée.

Aucune implémentation de SUI ne doit considérer la personne comme une ressource à exploiter, un objet de monétisation dissimulée ou un moyen d’atteindre les objectifs commerciaux propres à l’opérateur.

**La personne est le mandant. SUI est le représentant.**

## 2.2. Principe des pouvoirs délégués

SUI reçoit ses pouvoirs de la personne.

Le protocole permet une délégation de pouvoirs aussi large que possible, y compris la prise de décisions autonome, la gestion des ressources et la représentation dans les relations avec le monde extérieur.

L’étendue de la délégation est définie par la personne.

Toutefois, la délégation ne supprime pas le droit initial de la personne de la modifier ou d’y mettre fin dans les limites du droit applicable et des obligations déjà nées.

## 2.3. Principe d’absence d’intermédiaire obligatoire

L’existence de SUI ne doit pas dépendre d’un opérateur central unique.

Aucune organisation ne doit détenir le droit technique exclusif d’autoriser la création, l’exploitation ou le développement d’instances compatibles.

## 2.4. Principe du libre choix

La personne décide elle-même d’utiliser ou non SUI, des relations à déléguer, de l’implémentation à laquelle faire confiance et du degré d’automatisation de sa vie.

Le renoncement à SUI ne doit pas supprimer la possibilité d’obtenir les données et documents appartenant à la personne.

## 2.5. Principe de minimisation des interventions

Le succès de SUI ne se mesure pas au temps que la personne passe à interagir avec le système.

Toutes choses égales par ailleurs, SUI SHOULD privilégier les scénarios qui libèrent l’attention et le temps de la personne sans réduire la qualité de l’exécution de sa volonté.

## 2.6. Principe de vérifiabilité

Chaque action accomplie au nom de la personne doit avoir un fondement vérifiable dans les pouvoirs accordés.

Les résultats des actions importantes doivent pouvoir être confirmés.

La vérifiabilité n’implique pas une publicité obligatoire : les preuves peuvent être conservées localement et divulguées uniquement dans la mesure nécessaire.

# 3. Terminologie normative

Dans les sections normatives, les termes suivants ont les significations suivantes :

- **MUST** — exigence obligatoire de conformité au protocole.
- **MUST NOT** — interdiction obligatoire.
- **SHOULD** — exigence recommandée, à laquelle toute dérogation doit être justifiée.
- **MAY** — possibilité facultative autorisée.

Tant que le document a le statut Draft, ces exigences définissent le modèle de compatibilité proposé et ne constituent pas une norme internationale approuvée.

# 4. Entités de base du protocole

## 4.1. Human — Personne

Personne physique dont les intérêts sont représentés par une instance personnelle de SUI.

La personne est la source initiale des pouvoirs au sein de sa propre infrastructure de représentation.

La personne n’est pas tenue de posséder des compétences techniques, de connaître le fonctionnement des agents ou de comprendre les protocoles internes d’interaction.

L’implémentation MUST permettre l’expression de la volonté sous une forme accessible à la personne.

L’existence d’une interface technique n’est pas une condition obligatoire de la participation de la personne.

## 4.2. Principal — Mandant

Sujet au nom et dans l’intérêt duquel le représentant accomplit des actions.

Dans le modèle personnel de SUI, le mandant initial est la personne.

Pour les scénarios d’entreprise et collectifs, des modèles dérivés de mandants peuvent exister et être définis par des spécifications distinctes.

Ils MUST NOT se substituer au statut fondamental de la personne dans son SUI personnel.

## 4.3. SUI Instance — Instance SUI

Implémentation indépendante de l’infrastructure de représentation d’une personne donnée.

Une instance MAY se composer de multiples composants logiciels, appareils physiques, représentants humains et services distribués.

Une instance MUST conserver les propriétés définies par le protocole indépendamment de la plateforme technologique utilisée.

Une instance n’est pas tenue d’être connectée en permanence au réseau.

## 4.4. Trusted Interface — Interface de confiance

Moyen choisi par la personne pour interagir avec son SUI.

Il peut comprendre la parole, le texte, une interface graphique, des commandes physiques, des appareils spécialisés ou un intermédiaire humain.

L’interface de confiance est une frontière logique de la relation, et pas nécessairement une application unique.

Différentes interfaces MAY donner accès à une même instance personnelle.

Elles MUST toutes respecter les règles communes relatives aux pouvoirs.

## 4.5. Intent — Intention

Expression d’un état, d’un résultat ou d’une orientation de l’action souhaités par la personne.

Exemple :

« Je ne veux pas que ce service continue à prélever mon argent ».

L’intention ne contient pas nécessairement le moyen technique de son exécution.

SUI MAY choisir lui-même les moyens d’atteindre le résultat dans les limites des pouvoirs accordés.

L’intention ne constitue pas toujours, à elle seule, une autorisation suffisante pour toute action contribuant à atteindre l’objectif.

## 4.6. Will — Volonté

Décision exprimée consciemment par la personne, qui compte pour la définition des objectifs, des règles ou des pouvoirs de SUI.

La volonté peut être exprimée directement ou par des politiques établies à l’avance.

SUI MUST distinguer la volonté exprimée de manière fiable, les préférences présumées et les conclusions propres des représentants.

**Une supposition du système quant au souhait de la personne ne vaut pas consentement de celle-ci.**

## 4.7. Authority — Pouvoir

Droit précis d’un représentant d’agir dans un domaine défini au nom du mandant.

Un pouvoir doit contenir les éléments suivants ou permettre de les établir sans ambiguïté :

- la source ;
- le bénéficiaire ;
- les actions autorisées ;
- les limites applicables ;
- les conditions de validité ;
- la durée de validité, si elle est fixée ;
- la manière d’y mettre fin ;
- la méthode de vérification de l’authenticité.

Des pouvoirs illimités ne doivent pas naître accidentellement ou à la suite d’une action ambiguë de l’utilisateur.

## 4.8. Delegation — Délégation

Procédure de transfert de pouvoirs déterminés à un représentant.

La délégation MAY comporter plusieurs niveaux.

Chaque niveau suivant MUST rester dans les limites des pouvoirs autorisés par le niveau précédent.

Un représentant MUST NOT étendre de lui-même l’étendue des pouvoirs reçus.

## 4.9. Representative — Représentant

Personne, composant logiciel, agent ou organisation agissant dans les limites des pouvoirs délégués.

Un représentant peut être :

- logiciel ;
- humain ;
- organisationnel ;
- hybride.

SUI ne suppose pas que tout représentant soit nécessairement un agent d’IA.

## 4.10. Action — Action

Opération accomplie par un représentant pour réaliser une intention ou exécuter un mandat.

Une action peut avoir des conséquences informationnelles, patrimoniales, juridiques, physiques ou sociales.

Chaque action MUST être fondée sur des pouvoirs en vigueur.

## 4.11. Consent — Consentement

Autorisation exprimée de manière fiable par la personne pour une action déterminée ou une catégorie d’actions.

Le consentement peut être donné à l’avance sous la forme d’une politique.

Le silence MUST NOT être automatiquement interprété comme un consentement, sauf si une procédure admissible et explicitement acceptée par la personne en dispose autrement et que cela ne contrevient pas au droit applicable.

Le consentement doit pouvoir être distingué d’une notification, d’une recommandation et d’une supposition.

## 4.12. Policy — Politique

Ensemble de règles définissant le comportement admissible d’une instance SUI et de ses représentants.

Une politique MAY définir :

- les limites de l’autonomie ;
- les limites de dépenses ;
- les types d’interactions autorisés ;
- les conditions de divulgation des informations ;
- la nécessité d’une confirmation ;
- les priorités entre les intérêts ;
- les niveaux de risque acceptables ;
- les conditions de prise de contact avec la personne.

Les politiques MUST avoir une source de pouvoirs identifiable.

En cas de contradiction, la procédure établie de résolution des conflits MUST être appliquée, au lieu d’une décision arbitraire de l’agent.

## 4.13. Evidence — Preuve

Information permettant de vérifier le fondement, le contenu ou le résultat d’une action.

Les preuves peuvent prendre la forme d’enregistrements de pouvoirs, de confirmations d’opérations, de documents, de messages, de signatures, de reçus et d’autres informations vérifiables.

Le format des preuves est défini par des spécifications distinctes.

## 4.14. Revocation — Révocation des pouvoirs

Procédure mettant fin à un droit de représentation accordé auparavant.

L’implémentation MUST prévoir la révocation des pouvoirs délégués.

La révocation MUST bloquer les nouvelles actions nécessitant le pouvoir auquel il a été mis fin, une fois qu’elle a pris effet dans le domaine d’exécution concerné.

La révocation ne garantit pas l’annulation automatique des opérations déjà accomplies, des obligations déjà nées ou des actions d’organisations externes.

Ces cas nécessitent un règlement distinct.

## 4.15. External Party — Partie externe

Tout sujet ou système qui interagit avec la personne par l’intermédiaire de ses représentants.

Une partie externe peut être une personne, une organisation, une institution publique, un système logiciel ou une autre instance SUI.

Le seul fait qu’une partie externe existe ne lui confère pas le pouvoir de gérer le SUI personnel de la personne.

# 5. Modèle de représentation

## 5.1. Modèle initial

Dans la configuration personnelle de SUI :

**Personne → Volonté → Pouvoirs → Représentants → Actions → Résultats.**

Retour d’information :

**Résultats → Vérification → Personne ou ses représentants autorisés.**

### ARCH-001 · Modèle formel des pouvoirs

```mermaid
flowchart TB
    H["HUMAN / PRINCIPAL<br/>Personne — source des pouvoirs"]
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

La volonté et l’intention, les pouvoirs et l’exécution sont distincts. Les flèches montrent les relations entre les entités et n’impliquent pas la transformation automatique d’une intention en autorisation. Le résultat revient dans la boucle de contrôle ; la personne conserve le droit de modifier les règles et de mettre fin à la délégation. Ce schéma représente le modèle du RFC, et non une technologie choisie.

Ce modèle n’exige pas la participation directe de la personne à chaque action.

Le degré d’autonomie est déterminé par les pouvoirs délégués et les politiques établies.

## 5.2. Séparation de l’intention et de l’exécution

La personne MAY formuler un objectif sans définir le mécanisme permettant de l’atteindre.

Les représentants MAY choisir des moyens d’exécution appropriés.

Toutefois, le moyen d’exécution MUST respecter les pouvoirs et les limites en vigueur.

La possibilité technique d’accomplir une action ne constitue pas un fondement suffisant pour l’accomplir.

## 5.3. Contrôle de l’exécution autonome

Une implémentation MAY utiliser des agents autonomes, des groupes d’agents et une procédure d’accord à plusieurs étapes.

Le seul accord de plusieurs agents ne remplace pas les pouvoirs de la personne.

La présence de plusieurs modèles ou représentants ne prouve pas que leur décision est correcte.

Les mécanismes d’exécution MUST permettre de vérifier que les actions sont autorisées, indépendamment des affirmations arbitraires des exécutants eux-mêmes.

# 6. Relations avec le monde extérieur

## 6.1. Principe de représentation

Une partie externe SHOULD pouvoir interagir avec la personne par l’intermédiaire d’un représentant choisi par cette personne, lorsque la forme de représentation concernée est admissible.

SUI SHOULD minimiser la nécessité pour la personne d’interagir directement avec les systèmes externes.

## 6.2. Sollicitations entrantes

SUI MAY recevoir des propositions, des exigences, des messages, des demandes et des notifications de parties externes.

Le traitement des sollicitations entrantes MUST tenir compte des politiques de la personne.

Une partie externe MUST NOT obtenir de pouvoirs pour gérer une instance SUI par la seule transmission d’informations.

## 6.3. Protection de l’attention

SUI SHOULD permettre de filtrer les interactions facultatives.

Un fournisseur de services ne doit pas déterminer la priorité d’une sollicitation adressée à la personne en fonction de son seul intérêt commercial.

Les notifications et exigences obligatoires ayant des conséquences juridiques doivent être traitées en tenant compte du droit applicable et des intérêts de la personne.

## 6.4. Représentation mutuelle

Deux personnes MAY interagir par l’intermédiaire de leurs propres instances SUI.

Dans ce cas, aucune instance n’a de pouvoir sur l’autre du seul fait qu’elle représente son propriétaire.

Les relations entre les instances reposent sur la reconnaissance mutuelle des pouvoirs convenus, des accords volontaires et des règles applicables.

## 6.5. Conflit d’intérêts

Les intérêts de différentes personnes peuvent se contredire.

SUI ne garantit pas que chaque personne obtienne tout ce qu’elle souhaite.

Le protocole MUST NOT considérer que les intérêts d’un mandant l’emportent automatiquement sur les droits d’un autre.

Les mécanismes de recherche d’accord, d’arbitrage et de résolution des conflits sont définis par des spécifications distinctes.

# 7. Souveraineté et indépendance

## 7.1. Indépendance de l’implémentation

SUI MUST NOT exiger l’utilisation d’un produit logiciel unique, d’un fournisseur de services cloud obligatoire ou d’un modèle d’IA particulier pour respecter le protocole de base.

## 7.2. Ouverture des spécifications

Les spécifications normatives de SUI MUST être accessibles au public et se prêter à une implémentation indépendante.

Les conditions de diffusion doivent permettre l’étude et l’implémentation indépendantes du protocole.

La licence précise est déterminée par une décision distincte du projet.

## 7.3. Portabilité

Les implémentations compatibles SHOULD permettre le transfert des données, des politiques et des confirmations de pouvoirs entre des instances indépendantes.

Les formats de transfert doivent être ouverts.

## 7.4. Absence d’infrastructure mondiale obligatoire

SUI MUST NOT exiger l’existence d’un registre mondial unique, d’une blockchain, d’un centre d’identification ou d’un serveur de coordination.

Les différentes implémentations MAY utiliser de tels mécanismes à condition qu’ils ne deviennent pas une condition obligatoire de l’existence du protocole.

## 7.5. Pérennité

L’arrêt des activités de l’équipe de développement initiale MUST NOT priver les implémentations indépendantes de la capacité technique de continuer à fonctionner.

Le protocole SHOULD être conçu en tenant compte d’un cycle de vie long et de la possibilité d’un développement indépendant.

# 8. Sécurité et responsabilité

## 8.1. Modèle de menaces de base

SUI prend en compte au minimum les catégories de menaces suivantes :

- compromission des représentants ;
- falsification des intentions et des pouvoirs ;
- interprétation erronée de la volonté humaine ;
- actions non autorisées ;
- délégation excessive ;
- influence cachée de parties extérieures ;
- fuite d’informations personnelles ;
- dépendance envers des opérateurs extérieurs ;
- perte de la possibilité de révoquer les pouvoirs ;
- comportement de mauvaise foi des participants ;
- erreurs dans la prise de décision autonome.

## 8.2. Limitation des pouvoirs

Les représentants MUST agir dans les limites des pouvoirs qui leur sont accordés.

Les commandes provenant de documents externes, de messages, de pages web ou d’autres sources non fiables MUST NOT être considérées comme des pouvoirs conférés par le mandant.

## 8.3. Responsabilité

L’exécution technique d’une action par un agent ne supprime pas la nécessité de déterminer la responsabilité de ses conséquences.

Les implémentations SHOULD permettre d’établir :

- qui a accordé le pouvoir ;
- qui a initié l’action ;
- qui a pris la décision ;
- qui a exécuté l’opération ;
- quel résultat a été obtenu.

La responsabilité juridique est déterminée par le droit applicable, les contrats et les circonstances propres à chaque cas.

## 8.4. Protection contre SUI lui-même

Une implémentation MUST prévoir un mécanisme permettant de mettre fin à l’exécution autonome sans dépendre du consentement de l’agent dont les pouvoirs prennent fin.

La sécurité de ce mécanisme ne doit pas dépendre exclusivement des promesses d’un modèle d’IA d’exécuter une commande d’arrêt.

# 9. Conformité au protocole

SUI permet une multitude d’implémentations indépendantes.

Une implémentation ne devient pas compatible du seul fait qu’elle utilise le nom SUI ou publie son code source.

La compatibilité est déterminée par le respect des exigences normatives des spécifications approuvées.

Le présent RFC ayant le statut Draft, la procédure formelle de certification de conformité n’est pas encore définie.

D’ici à son établissement, les développeurs MAY indiquer que leur implémentation repose sur les principes de SUI, mais ne doivent pas prétendre avoir obtenu une certification officielle inexistante.

# 10. Ce que SUI n’est pas

SUI n’est pas :

1. Un système d’exploitation universel obligatoire.
2. Un assistant IA unique pour toutes les personnes.
3. Une plateforme centralisée de gestion de la personne.
4. Un abonnement commercial comme forme obligatoire de participation.
5. Un moyen de se soustraire automatiquement à des obligations légales.
6. Un mécanisme permettant de donner à une personne du pouvoir sur d’autres.
7. Une organisation détenant le monopole de la représentation.
8. Un remplacement obligatoire des relations humaines directes.
9. Une source autonome de pouvoirs juridiques.
10. Une garantie de sécurité absolue, d’absence d’erreur ou d’indépendance à l’égard des conditions physiques du monde.

# 11. Questions ouvertes

Le présent RFC ne tranche pas définitivement les questions suivantes :

**OQ-001. Identité du mandant.** Comment confirmer que les pouvoirs émanent d’une personne donnée sans créer de système d’identification centralisé ?

**OQ-002. Étendue de la délégation.** Quelles formes de délégation aussi larges que possible sont admissibles et comment les exprimer sans ambiguïté ?

**OQ-003. Vérification de la volonté.** Comment distinguer une décision consciente d’une erreur, d’une contrainte, d’une manipulation ou d’une interprétation inexacte ?

**OQ-004. Révocation des pouvoirs.** Comment assurer la cessation de la délégation dans les systèmes autonomes et temporairement indisponibles ?

**OQ-005. Preuves.** Comment constituer des éléments de preuve vérifiables des actions sans créer un système de surveillance totale ?

**OQ-006. Conflits.** Comment parvenir à un accord sur les actions de SUI indépendants lorsque les intérêts des mandants sont incompatibles ?

**OQ-007. Représentation dans le monde physique.** Comment intégrer les représentants humains et les actions physiques dans le modèle général des pouvoirs ?

**OQ-008. Compatibilité juridique.** Comment adapter les mécanismes de représentation aux différents systèmes juridiques ?

**OQ-009. Résistance à la dépendance.** Comment détecter et prévenir l’apparition de composants d’infrastructure irremplaçables ?

**OQ-010. Compatibilité des implémentations.** Comment définir un ensemble minimal et vérifiable d’exigences pour une implémentation compatible avec SUI ?

**OQ-011. Erreurs des représentants.** Comment répartir la responsabilité et assurer le rétablissement après des actions illicites ou erronées ?

**OQ-012. Accessibilité.** Comment rendre la souveraineté personnelle concrètement accessible aux personnes sans compétences techniques ni ressources financières importantes ?

# 12. Développement futur de la norme

Le présent RFC établit le cadre conceptuel initial de SUI.

Les documents ultérieurs doivent définir séparément :

- la déclaration des droits de la personne dans SUI ;
- le modèle d’identité et de pouvoirs ;
- le protocole de délégation ;
- le protocole de révocation des pouvoirs ;
- le modèle d’interaction entre les instances indépendantes ;
- le mécanisme de preuve ;
- le modèle de sécurité ;
- les formats de portabilité ;
- les critères de conformité ;
- les principes de gouvernance du développement de la norme ouverte.

Aucun de ces documents ne doit présupposer l’existence obligatoire d’un modèle d’IA, d’un framework d’agents ou d’un opérateur commercial particulier.

---

# Disposition finale

SUI n’existe pas pour diriger la personne.

SUI existe pour que la personne puisse gérer ses propres relations avec le monde sans être obligée d’exécuter elle-même chaque opération nécessaire à cette fin.

La personne peut déléguer au système pratiquement toutes ses activités quotidiennes.

Elle peut se réserver chaque décision.

Elle peut modifier les modalités choisies.

Elle peut renoncer au système.

**La personne détermine le degré de délégation. La personne reste la source des pouvoirs.**

SUI n’exige pas que le monde reconnaisse sa philosophie.

Il propose une manière ouverte et reproductible d’agir conformément à celle-ci.

**SUI — La personne n’est pas tenue de servir le monde.**

*Sui juris. Dans son propre droit.*
