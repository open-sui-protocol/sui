[Русский](../../../whitepaper/WHITEPAPER.ru.md) · [English](../../en/whitepaper/WHITEPAPER.ru.md) · [简体中文](../../zh-Hans/whitepaper/WHITEPAPER.ru.md) · [العربية](../../ar/whitepaper/WHITEPAPER.ru.md) · [Español](../../es/whitepaper/WHITEPAPER.ru.md) · [Português](../../pt-BR/whitepaper/WHITEPAPER.ru.md) · [Français](WHITEPAPER.ru.md)

# SUI : un protocole ouvert de souveraineté personnelle

**Livre blanc conceptuel · brouillon v0.2 · 18 novembre 2026**

> Ce document explique le problème que SUI cherche à résoudre, la manière dont il est envisagé de répartir les pouvoirs et ce qui reste à vérifier. Il développe le [manifeste SUI v0.1](../manifesto/MANIFESTO.ru.md), sans le remplacer. Les scénarios et le modèle de mandat décrits sont des propositions à discuter, et non la spécification d’un système opérationnel, un avis juridique ou des décisions techniques adoptées.

La définition actuelle repose sur [ADR-0001](../architecture/decisions/0001-protocol-identity.md). [SUI-RFC-0001](../rfc/SUI-RFC-0001.ru.md) présente le cadre conceptuel et les exigences normatives proposées ; son statut est Draft.

SUI décrit les relations et les pouvoirs indépendamment des technologies. L’IA, Paperclip, une LLM particulière, un opérateur ou notre infrastructure ne sont pas obligatoires. Une implémentation peut inclure des représentants humains, des organisations et des moyens logiciels. Dans les situations décrites ci-dessous, les actions sont accomplies par les représentants et les implémentations du protocole.

## 1. Thèse

La personne vit dans un monde où, pour accomplir une action simple, elle doit maîtriser une multitude d’interfaces conçues par d’autres, suivre les procédures des organisations, surveiller les conditions et prouver sans cesse son droit d’agir dans son propre intérêt. Ce fonctionnement du monde lui coûte du temps et de l’attention et la rend dépendante d’intermédiaires.

SUI propose un autre point de départ : **la personne est la finalité et la source des pouvoirs ; les systèmes et les représentants servent les objectifs qu’elle a choisis**. La personne doit pouvoir établir ses propres règles d’interaction avec le monde et confier une partie du travail à une infrastructure de confiance, tout en conservant le droit de comprendre, de limiter, de révoquer et de vérifier le mandat.

Le « monde » désigne ici plus que l’internet. Il comprend les banques et les institutions publiques, les employeurs et les entreprises, les services et les communautés, les autres personnes et les circonstances physiques de la vie quotidienne. Une interface numérique peut faciliter ces relations, mais elle n’en détermine pas le sens.

## 2. Le problème : asymétrie de l’attention et des pouvoirs

Chaque organisation extérieure optimise ses propres processus et propose à la personne son propre parcours : espace personnel, application, formulaire, notification, file d’attente, contrat. Pris séparément, chaque parcours peut sembler raisonnable. Ensemble, ils font porter à la personne le travail nécessaire pour mettre tous ces systèmes en accord avec sa vie.

La personne dispose souvent d’un droit de choix formel, mais paie un prix pratique élevé pour l’exercer : comprendre, comparer, refuser, prouver, contester. L’automatisation du côté de la partie extérieure augmente le nombre de prises de contact et la rapidité des demandes ; la personne doit toujours y répondre manuellement. Même un assistant utile peut accroître la dépendance s’il contrôle l’accès aux données, dissimule les règles ou commence à optimiser l’engagement au lieu de servir les intérêts de son propriétaire.

Pour la dimension numérique de ce problème, [le W3C décrit l’asymétrie de l’automatisation](https://www.w3.org/TR/privacy-principles/) : une organisation peut recueillir et traiter automatiquement des informations, tandis que la personne doit défendre manuellement ses intérêts. [Les principes éthiques du W3C](https://www.w3.org/TR/ethical-web-principles/) placent également au premier plan la dignité et l’autonomie de la personne sur le web. Pour SUI, ce sont des observations connexes utiles ; l’ambition du projet couvre un monde plus vaste.

SUI part d’une hypothèse vérifiable : si la personne dispose de sa propre infrastructure de représentation tenue de lui rendre des comptes, certaines interactions inutiles pourront être éliminées ou déléguées sans perte de contrôle. Cette hypothèse doit être vérifiée dans des relations réelles et non acceptée sur parole.

## 3. La réponse proposée

[ARCH-001](../architecture/diagrams/README.md) distingue six entités : personne → volonté et intentions → pouvoirs et limites → représentants → actions → résultat et confirmation. La vérification du résultat revient dans la boucle de contrôle, et la personne conserve le droit de modifier les règles et de mettre fin à la délégation.

Une intention ne vaut pas autorisation d’employer n’importe quel moyen pour atteindre l’objectif. Une supposition du représentant ne vaut pas consentement. La possibilité technique d’une action ne crée pas de pouvoir. Un représentant peut être une personne, une organisation, un composant logiciel ou un système hybride.

Une interface de confiance est le moyen choisi par la personne pour entretenir ses relations avec ses représentants. Elle peut comprendre plusieurs canaux et un intermédiaire humain. Le protocole n’exige ni application unique ni IA obligatoire.

Le schéma contextuel précédent est conservé dans l’historique des diagrammes. Aucun schéma ne garantit l’automatisation de toute interaction ni la création de pouvoirs juridiques.

## 4. Le mandat comme notion centrale

La question clé du projet est la suivante : **qu’est-ce que la personne a précisément autorisé le représentant à faire en son nom ?** Les mots « consentement » et « contrôle » resteront vides de sens tant qu’il ne sera pas possible d’y répondre pour une situation donnée.

Il est proposé de décrire chaque mandat important à partir de sept questions :

| Question | Ce qu’il faut déterminer |
| --- | --- |
| Objectif | Quel résultat la personne souhaite-t-elle obtenir ? |
| Objet | À quelles relations, données et actions le mandat se rapporte-t-il ? |
| Limite | Qu’est-ce qui est interdit ou exige une décision distincte de la personne ? |
| Durée et révocation | Pendant quelle période et à quelles conditions le mandat est-il valide, et comment y mettre fin ? |
| Fondement | Quelles informations et règles sont utilisées ? |
| Obligation de rendre des comptes | Comment la personne sera-t-elle informée de l’action, du résultat et des erreurs ? |
| Autres personnes | Les droits et intérêts de qui peuvent être touchés ? |

Il s’agit d’un **cadre de recherche**, et non d’un format de données convenu ou d’une forme juridique universelle. Il faut examiner séparément quels mandats sont admissibles selon les circonstances, comment la volonté personnelle est confirmée, ce qui se passe en cas de litige et quand la personne doit prendre elle-même la décision.

## 5. Trois situations pour vérifier l’idée

### Prise de contact inutile

Une banque propose un nouveau produit à une personne. Celle-ci a défini à l’avance les offres qu’elle souhaite voir. Dans le modèle proposé, une implémentation de SUI peut examiner la prise de contact et ne pas la déranger si l’offre ne correspond pas à ces règles. La personne doit toutefois pouvoir consulter l’historique des prises de contact filtrées et modifier la règle. Cette situation permet de vérifier la liberté de l’attention, la transparence du filtrage et l’absence d’intérêt commercial caché de SUI.

### Exigence obligatoire

Une autorité publique ou une autre partie présente une exigence qu’il n’est pas possible d’ignorer simplement. Une réalisation de SUI peut aider à vérifier sa source, son délai, son contenu et les possibilités de réponse disponibles. Si la question exige une décision personnelle ou ne peut juridiquement pas être déléguée, le représentant s’adresse à la personne. Les limites de la représentation sont ici mises à l’épreuve : le système ne doit pas présenter un silence commode comme l’exécution légale d’une obligation.

### Une affaire quotidienne dans le monde physique

Une personne souhaite organiser des travaux de rénovation chez elle ou une rencontre avec une autre personne, sans passer du temps à correspondre avec une dizaine de services et à se mettre d’accord sur les horaires. Une réalisation de SUI peut aider à comparer les offres et à parvenir à des accords dans les limites du mandat. Un accord qui touche à l’argent, à la sécurité, à l’accès au logement ou à la liberté d’une autre personne exige des limites définies séparément. Cet exemple montre pourquoi SUI ne peut pas être réduit au « monde numérique ».

Ces situations ne prouvent pas la faisabilité de SUI. Elles fournissent matière à examiner où se situe la limite utile de l’automatisation et où la participation de la personne est nécessaire.

## 6. Critères d’évaluation des solutions

Chaque proposition relative à SUI doit répondre à une question issue de la discussion initiale : **quelle liberté garantit-elle à la personne ?** Les critères suivants sont proposés pour une comparaison conceptuelle :

- **Vie libérée :** le temps et l’attention que la personne consacre inutilement sont-ils réduits ?
- **Préservation de la volonté :** la personne peut-elle comprendre, modifier et révoquer le mandat ?
- **Obligation de rendre compte :** les fondements, les actions, les résultats et les erreurs sont-ils visibles ?
- **Indépendance :** est-il possible de remplacer le développeur, l’opérateur, le modèle et l’infrastructure sans perdre le contrôle ?
- **Respect des autres :** la liberté d’une personne se transforme-t-elle en contrainte ou en préjudice pour une autre ?
- **Reproductibilité :** une personne ou une communauté pourra-t-elle à l’avenir déployer et maintenir indépendamment une réalisation de SUI ?

Les indicateurs et les méthodes de mesure restent à élaborer. La seule augmentation du nombre d’actions réalisées ou du temps passé dans l’interface ne constituera pas une preuve suffisante de réussite : le [manifeste](../manifesto/MANIFESTO.ru.md) propose de juger selon le critère de la vie libérée.

## 7. Ouverture, résilience et limites de la promesse

SUI est conçu comme ouvert et décentralisé : sans opérateur central, service infonuagique ou fournisseur de modèle obligatoire, ni auteur irremplaçable. La possibilité d’une reproduction indépendante est importante tant pour la liberté de la personne que pour la pérennité de l’idée.

Le développement est mené dans un GitLab privé. Les conditions de diffusion de la version publiée sont indiquées dans la [politique de licence](../LICENSING.md) et dans [LICENSE](../../../LICENSE). Les règles de gouvernance restent une question ouverte. Tant qu’il n’existe ni réalisation ni modèle d’exploitation éprouvé, on ne peut pas affirmer que l’indépendance promise est déjà acquise.

Une autre limite tient au fait que SUI ne peut pas supprimer les obligations de la personne, les droits d’autrui, les conflits d’intérêts et les erreurs du monde. Sa tâche est de donner à la personne une représentation plus forte et plus compréhensible, sans s’approprier sa volonté.

## 8. Ce qu’il faut résoudre avant la spécification technique

1. Décrire les types de mandats et les limites de leur révocation à partir de plusieurs situations réelles.
2. Préciser quand une action touche aux droits d’une autre personne et qui est en droit de la contester.
3. Examiner les menaces : abus de la part du représentant, substitution de volonté, fuite d’informations, dépendance à l’égard de l’opérateur, confiance infondée dans le résultat.
4. Vérifier quelles actions peuvent effectivement être déléguées dans différents contextes juridiques et sociaux.
5. Définir les règles d’évolution du projet et les modalités de vérification des droits relatifs au futur code logiciel et aux dépendances conformément à la [politique de licence](../LICENSING.md).
6. Comparer les options techniques et consigner le choix dans un ADR seulement après ces étapes.

La liste des questions détaillées se trouve dans le [registre des questions ouvertes](../docs/open-questions.md). La prochaine étape utile consiste à prendre une situation de la vie courante et à la suivre depuis la volonté de la personne jusqu’au résultat extérieur, en relevant chaque mandat, confirmation, risque, droit d’autrui et possibilité de révocation.

## 9. Statut et invitation à la discussion

Ce livre blanc constitue un premier lien entre le manifeste et les recherches et solutions futures. Les **points de départ** présentés ici sont tirés du manifeste et du schéma conceptuel ; les scénarios, les questions relatives aux mandats et les critères de vérification sont proposés à la discussion. La définition de SUI comme protocole ouvert a été adoptée dans ADR-0001. Les normes détaillées des RFC restent à l’état Draft ; ce texte ne choisit ni la pile technique, ni le statut juridique du représentant, ni les mécanismes de gouvernance.

L’objectif de la discussion n’est pas de rendre le document convaincant à tout prix. Il consiste à déterminer où l’idée de SUI donne une liberté réelle à la personne, où elle crée de nouvelles dépendances et ce qu’il faut modifier avant de construire le système.
