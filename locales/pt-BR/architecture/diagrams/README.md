[Русский](../../../../architecture/diagrams/README.md) · [English](../../../en/architecture/diagrams/README.md) · [简体中文](../../../zh-Hans/architecture/diagrams/README.md) · [العربية](../../../ar/architecture/diagrams/README.md) · [Español](../../../es/architecture/diagrams/README.md) · [Português](README.md) · [Français](../../../fr/architecture/diagrams/README.md)

# ARCH-001 · Modelo formal de poderes

O diagrama integra o [SUI-RFC-0001, seção 5.1](../../rfc/SUI-RFC-0001.ru.md). O status do modelo é Draft. [Código-fonte Mermaid](ARCH-001.mmd).

```mermaid
flowchart TB
    H["HUMAN / PRINCIPAL<br/>A pessoa é a fonte dos poderes"]
    W["WILL / INTENT<br/>Vontade e intenções"]
    P["AUTHORITY / POLICY<br/>Poderes e limitações"]
    R["REPRESENTATIVES<br/>Agentes e outros representantes"]
    A["ACTION<br/>Ações permitidas no mundo exterior"]
    E["RESULT / EVIDENCE<br/>Resultado e sua comprovação"]
    H --> W
    W --> P
    P --> R
    R --> A
    A --> E
    E -.->|"Verificação e retorno"| H
    H -.->|"Alteração das regras e revogação de poderes"| P
```

Intenção, poder e ação são distintos. As setas não concedem poderes automaticamente: as ações são limitadas pela delegação vigente. A verificação do resultado fecha o ciclo de controle; a revogação não significa o cancelamento automático de ações já realizadas.

Um representante pode ser uma pessoa, uma organização, um componente de software ou uma combinação dessas formas. IA não é obrigatória. As formas de expressão da vontade, confirmação do consentimento e comprovação não estão vinculadas a uma única plataforma.

## Fontes e histórico dos diagramas

- [Diagrama contextual anterior v0.1](ARCH-001-context-v0.1.mmd): pessoa, interface confiável, funções dos representantes, limite e mundo.

A designação ARCH-001 no RFC atual refere-se ao modelo de poderes. O diagrama anterior foi preservado sob um nome separado para fins de rastreabilidade. Ele ilustra o contexto da representação; seus blocos não exigem uma estrutura de software específica.
