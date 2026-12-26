[Русский](../../../docs/documentation-rules.md) · [English](../../en/docs/documentation-rules.md) · [简体中文](../../zh-Hans/docs/documentation-rules.md) · [العربية](../../ar/docs/documentation-rules.md) · [Español](../../es/docs/documentation-rules.md) · [Português](../../pt-BR/docs/documentation-rules.md) · [Français](documentation-rules.md)

# Règles de gestion de la documentation

La documentation constitue la base de travail de SUI et un guide pour les décisions futures. Le format principal est Markdown ; les diagrammes sont rédigés en Mermaid à côté du texte explicatif. La langue des documents principaux est le russe. Lorsque des traductions sont disponibles, la version d’origine et le statut de la traduction doivent être indiqués explicitement.

## Statut des affirmations

Chaque texte important distingue un **principe**, une **proposition**, une **hypothèse**, une **question ouverte** et une **décision acceptée**. L’absence d’objection ne transforme pas une proposition en décision. Les technologies, les protocoles, les fournisseurs, la licence et les échéances ne sont pas déclarés choisis sans décision consignée.

## Comment modifier les documents

1. Expliquez quelle liberté de la personne est touchée par le changement et pourquoi celui-ci est nécessaire.
2. Indiquez les documents concernés et mettez à jour les liens, le schéma et la liste des questions ouvertes.
3. Pour un choix architectural, rédigez un ADR : contexte, options, décision, conséquences et statut.
4. Distinguez les faits et les citations issus de la discussion initiale de la nouvelle rédaction et de l’interprétation.
5. Conservez l’historique des changements importants ; ne réécrivez pas les décisions passées rétroactivement sans signaler leur révision.

Les documents doivent être compréhensibles pour une personne qui ne connaît pas l’implémentation envisagée. Chaque diagramme comporte une explication textuelle et chaque abréviation est développée à sa première occurrence. Les liens utilisent des chemins relatifs à l’intérieur du dépôt.

## Source de référence

L’historique du dépôt GitLab dans la branche `main` est la source des documents à jour. Les statuts Draft, proposé et accepté conservent chacun leur signification propre ; un commit ne vaut pas approbation d’une norme. Le dossier local est une copie de travail : avant de commencer, il faut récupérer les modifications depuis GitLab, puis y envoyer les modifications terminées et vérifier que les commits correspondent. Les modifications locales non enregistrées ne sont pas considérées comme l’état publié du projet.

Le [manifeste v0.1](../manifesto/MANIFESTO.ru.md) d’origine est conservé sans modification éditoriale. Les nouvelles versions sont discutées séparément. Pour le diagramme ARCH-001, la source modifiable est le [fichier Mermaid](../architecture/diagrams/ARCH-001.mmd) ; les images fournies servent à une vérification visuelle et ne remplacent pas la source textuelle. Les PDF et les sites, s’ils sont créés, seront dérivés des documents dans Git.

## Protocole et implémentations

Les exigences générales de SUI décrivent les relations et les pouvoirs. Les choix technologiques d’une implémentation particulière ne deviennent pas automatiquement des exigences du protocole. Distinguez la volonté, l’intention, le consentement, le pouvoir, l’action et la preuve conformément au Draft RFC-0001.

Le RFC Draft contient des normes proposées. Un ADR consigne une décision particulière explicitement acceptée. Le livre blanc explique l’idée ; il ne redéfinit pas les exigences normatives. Pour chaque modification du RFC, indiquez la version, le statut et le fondement. L’original fourni est conservé séparément de la version comportant le diagramme.
