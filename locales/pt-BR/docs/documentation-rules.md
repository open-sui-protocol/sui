[Русский](../../../docs/documentation-rules.md) · [English](../../en/docs/documentation-rules.md) · [简体中文](../../zh-Hans/docs/documentation-rules.md) · [العربية](../../ar/docs/documentation-rules.md) · [Español](../../es/docs/documentation-rules.md) · [Português](documentation-rules.md) · [Français](../../fr/docs/documentation-rules.md)

# Regras de manutenção da documentação

A documentação é a base de trabalho do SUI e uma referência para decisões futuras. O formato principal é Markdown; os diagramas são escritos em Mermaid junto ao texto explicativo. O idioma dos documentos principais é o russo. Quando houver traduções, a versão original e o status da tradução deverão ser indicados explicitamente.

## Status das afirmações

Cada texto relevante distingue **princípio**, **proposta**, **hipótese**, **questão em aberto** e **decisão aceita**. A ausência de objeções não transforma uma proposta em decisão. Tecnologias, protocolos, provedores, licença e prazos não são declarados escolhidos sem uma decisão registrada.

## Como alterar documentos

1. Explique que liberdade da pessoa é afetada pela alteração e por que ela é necessária.
2. Indique os documentos afetados e atualize os links, o diagrama e a lista de questões em aberto.
3. Para uma escolha arquitetural, documente um ADR: contexto, alternativas, decisão, consequências e status.
4. Separe fatos e citações da discussão original da nova redação e interpretação.
5. Preserve o histórico de alterações significativas; não reescreva decisões passadas retroativamente sem uma nota sobre sua revisão.

Os documentos devem ser compreensíveis para uma pessoa sem conhecimento da implementação prevista. Cada diagrama tem uma explicação textual e cada abreviação tem seu significado explicitado na primeira ocorrência. Os links usam caminhos relativos dentro do repositório.

## Fonte da verdade

O histórico do repositório GitLab na branch `main` é a fonte dos documentos atuais. Os status Draft, proposto e aceito mantêm significados distintos; um commit não constitui a aprovação de um padrão. A pasta local é uma cópia de trabalho: antes de começar, é preciso obter as alterações do GitLab e, após concluir as alterações, enviá-las para lá e verificar se os commits coincidem. Edições locais não salvas não são consideradas o estado publicado do projeto.

O [manifesto v0.1](../manifesto/MANIFESTO.ru.md) original é preservado sem alterações editoriais. Novas versões são discutidas separadamente. Para o diagrama ARCH-001, o código-fonte editável é o [arquivo Mermaid](../architecture/diagrams/ARCH-001.mmd); as imagens fornecidas servem para comparação visual, e não substituem o código-fonte textual. PDFs e sites, caso sejam criados, serão derivados dos documentos no Git.

## Protocolo e implementações

Os requisitos gerais do SUI descrevem relações e poderes. As decisões tecnológicas de uma implementação específica não se tornam automaticamente requisitos do protocolo. Distinga vontade, intenção, consentimento, poder, ação e prova conforme o Draft RFC-0001.

O RFC Draft contém normas propostas. Um ADR registra uma decisão específica e explicitamente aceita. O white paper explica a ideia; ele não redefine os requisitos normativos. Em cada alteração do RFC, indique a versão, o status e o fundamento. O original fornecido é mantido separado da versão com o diagrama.
