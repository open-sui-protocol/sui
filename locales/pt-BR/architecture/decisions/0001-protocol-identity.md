[Русский](../../../../architecture/decisions/0001-protocol-identity.md) · [English](../../../en/architecture/decisions/0001-protocol-identity.md) · [简体中文](../../../zh-Hans/architecture/decisions/0001-protocol-identity.md) · [العربية](../../../ar/architecture/decisions/0001-protocol-identity.md) · [Español](../../../es/architecture/decisions/0001-protocol-identity.md) · [Português](0001-protocol-identity.md) · [Français](../../../fr/architecture/decisions/0001-protocol-identity.md)

# ADR-0001: SUI como protocolo aberto de soberania pessoal

- **Status:** aceito
- **Data:** 2026-11-18
- **Fundamento:** indicação direta do autor do projeto na sessão de trabalho de 18 de novembro de 2026; SUI-RFC-0001 fornecido.

## Contexto

Os primeiros documentos descreviam o SUI como uma infraestrutura de representação. Essa formulação poderia confundir o próprio protocolo com uma de suas implementações. Para que ele possa ser reproduzido de forma independente, é necessário definir explicitamente o objeto do projeto.

## Decisão

SUI é o Open Personal Sovereignty Protocol, um protocolo aberto de soberania pessoal. Ele descreve a origem dos poderes, a expressão da vontade, a delegação, o consentimento, a verificação da execução e a revogação. Seu objeto são as relações da pessoa com o mundo inteiro.

SUI não é um produto de software e não pertence a uma implementação específica. IA não é uma condição obrigatória. Paperclip, LLM, operador e a futura infraestrutura do projeto não definem o SUI. São possíveis implementações pessoais, coletivas, comerciais, locais e outras. Deve ser possível criar uma implementação compatível sem autorização dos autores originais.

## Consequências

Os documentos distinguem protocolo, implementação e instância pessoal. Os requisitos de compatibilidade são formulados por meio de propriedades das relações e dos poderes. As decisões tecnológicas dizem respeito a uma implementação específica, salvo quando um requisito geral for justificado separadamente.

O texto completo do RFC-0001 permanece Draft: esta decisão aceita a definição e a independência do protocolo, e não todos os futuros mecanismos técnicos. A licença ainda não foi escolhida; a abertura das especificações e as condições para implementação independente precisam ser garantidas antes do lançamento público. O manifesto v0.1 é preservado como texto histórico original.

## Verificação

Um requisito geral proposto deve poder ser explicado sem a escolha obrigatória de uma LLM, plataforma ou operador central. A presença de representantes humanos deve ser permitida. Os critérios de compatibilidade e os modelos coletivos de principais são desenvolvidos separadamente.

## Nota histórica sobre a licença

A frase «A licença ainda não foi escolhida» acima reflete a situação em 18 de novembro de 2026. A primeira versão foi adotada sob CC BY 4.0; desde v0.1.1-draft aplica-se a [política MITNC-1.0](../../LICENSING.md), preservando os direitos concedidos anteriormente. A definição do protocolo e os princípios arquiteturais deste ADR são mantidos.
