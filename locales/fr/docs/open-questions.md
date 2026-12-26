[Русский](../../../docs/open-questions.md) · [English](../../en/docs/open-questions.md) · [简体中文](../../zh-Hans/docs/open-questions.md) · [العربية](../../ar/docs/open-questions.md) · [Español](../../es/docs/open-questions.md) · [Português](../../pt-BR/docs/open-questions.md) · [Français](open-questions.md)

# Questions ouvertes

Cette liste présente les sujets sur lesquels le projet n’a pas encore pris de décision. Les réponses doivent être élaborées par la discussion et, pour les choix architecturaux, dans des ADR.

1. Comment faire évoluer le manifeste après v0.1 tout en conservant le texte initial et l’historique des discussions ?
2. Comment nommer et décrire les libertés que SUI doit garantir dans les relations de la personne avec le monde entier ?
3. Comment interpréter « mandant unique » lorsqu’une action touche d’autres personnes et leurs droits ?
4. Comment une personne définit-elle, vérifie-t-elle, limite-t-elle et révoque-t-elle un mandat ?
5. Que signifient exactement les rôles juridique, de protection et d’exécution ? Où se situent leurs limites ?
6. Quelles actions exigent un consentement distinct de la personne et lesquelles peuvent être incluses dans un mandat défini à l’avance ?
7. Comment garantir la vérifiabilité, la correction des erreurs, la possibilité de se retirer et la portabilité sans créer un nouveau centre de pouvoir ?
8. Quel modèle de gouvernance d’un projet ouvert préservera l’indépendance des personnes et la possibilité de développement ?
9. Comment vérifier les droits relatifs aux contributions futures et aux dépendances ? La [politique MITNC-1.0](../LICENSING.md) a été adoptée pour les contenus originaux et les futurs développements propres ; les droits CC BY 4.0 accordés antérieurement sont maintenus.
10. Quand et selon quelles conditions vérifiables ouvrir le dépôt au public ?
11. Comment débattre d’une déclaration des droits et la mettre en relation avec les normes juridiques existantes ?
12. Quelles menaces pour l’indépendance du projet et la sécurité des participants faut-il décrire avant la publication publique ?

## Questions relatives au protocole

RFC-0001 contient un registre distinct OQ-001–OQ-012 : identité, délégation, vérification de la volonté, révocation, preuves, conflits, représentation physique, compatibilité juridique, dépendance, compatibilité des implémentations, erreurs et accessibilité. Les numéros OQ renvoient à la [section 11 du RFC](../rfc/SUI-RFC-0001.ru.md) ; les points ci-dessus sont des sujets éditoriaux du projet.

La définition de SUI comme protocole et le caractère facultatif de l’AI sont établis dans [ADR-0001](../architecture/decisions/0001-protocol-identity.md). Les formats concrets, les mécanismes, les critères de conformité et les modèles dérivés de mandants pour les scénarios collectifs restent à définir.
