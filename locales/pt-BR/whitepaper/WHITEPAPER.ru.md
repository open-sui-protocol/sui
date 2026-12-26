[Русский](../../../whitepaper/WHITEPAPER.ru.md) · [English](../../en/whitepaper/WHITEPAPER.ru.md) · [简体中文](../../zh-Hans/whitepaper/WHITEPAPER.ru.md) · [العربية](../../ar/whitepaper/WHITEPAPER.ru.md) · [Español](../../es/whitepaper/WHITEPAPER.ru.md) · [Português](WHITEPAPER.ru.md) · [Français](../../fr/whitepaper/WHITEPAPER.ru.md)

# SUI: protocolo aberto de soberania pessoal

**White paper conceitual · rascunho v0.2 · 18 de novembro de 2026**

> Este documento explica qual problema SUI resolve, como se propõe distribuir os poderes e o que ainda precisa ser verificado. Ele desenvolve o [manifesto SUI v0.1](../manifesto/MANIFESTO.ru.md), sem substituí-lo. Os cenários e o modelo de mandato descritos são propostas para discussão, não uma especificação de um sistema em funcionamento, um parecer jurídico ou decisões técnicas adotadas.

A definição atual tem como fundamento o [ADR-0001](../architecture/decisions/0001-protocol-identity.md). O [SUI-RFC-0001](../rfc/SUI-RFC-0001.ru.md) apresenta a base conceitual e os requisitos normativos propostos; seu status é Draft.

SUI descreve relações e poderes independentemente das tecnologias. IA, Paperclip, uma LLM específica, um operador ou nossa infraestrutura não são condições obrigatórias. Uma implementação pode incluir representantes humanos, organizações e recursos de software. Nas situações descritas abaixo, as ações são executadas por representantes e implementações do protocolo.

## 1. Tese

A pessoa vive em um mundo onde, para realizar uma ação simples, precisa dominar inúmeras interfaces de terceiros, seguir procedimentos de organizações, acompanhar condições e provar repetidamente seu direito de agir em seus próprios interesses. O preço dessa organização do mundo é medido em tempo, atenção e dependência de intermediários.

SUI propõe outro ponto de partida: **a pessoa é o objetivo e a fonte dos poderes; sistemas e representantes servem aos objetivos escolhidos por ela**. A pessoa deve poder estabelecer suas próprias regras de interação com o mundo e confiar parte do trabalho a uma infraestrutura de confiança, mantendo o direito de compreender, limitar, revogar e verificar o mandato.

Aqui, «mundo» significa mais do que a internet. São bancos e órgãos públicos, empregadores e empresas, serviços e comunidades, outras pessoas e as circunstâncias físicas da vida cotidiana. Uma interface digital pode ajudar nessas relações, mas não determina seu significado.

## 2. O problema: assimetria de atenção e poderes

Cada organização externa otimiza seus próprios processos e oferece à pessoa seu próprio caminho: uma área de usuário, um aplicativo, um formulário, uma notificação, uma fila, um contrato. Isoladamente, cada caminho pode parecer razoável. Juntos, eles transferem para a pessoa o trabalho de conciliar todos esses sistemas com sua vida.

A pessoa frequentemente tem o direito formal de escolher, mas arca com um alto custo prático para exercê-lo: entender, comparar, recusar, comprovar, recorrer. A automação do lado externo aumenta o número de contatos e a velocidade das exigências; a pessoa ainda precisa responder manualmente. Mesmo um assistente útil pode aumentar a dependência se controlar o acesso aos dados, ocultar as regras ou começar a otimizar o engajamento em vez de atender aos interesses de seu proprietário.

Na parte digital desse problema, o [W3C descreve a assimetria da automação](https://www.w3.org/TR/privacy-principles/): uma organização pode coletar e processar informações automaticamente, enquanto a pessoa precisa proteger seus interesses de forma manual. Os [princípios éticos do W3C](https://www.w3.org/TR/ethical-web-principles/) colocam separadamente a dignidade e a autonomia da pessoa na web em primeiro plano. Para SUI, essas são observações relacionadas e úteis; a proposta do projeto abrange um mundo mais amplo.

SUI parte de uma hipótese verificável: se a pessoa tiver sua própria infraestrutura de representação, que preste contas a ela, parte das interações desnecessárias poderá ser eliminada ou delegada sem perda de controle. Essa hipótese precisa ser testada em relações reais, não aceita como questão de fé.

## 3. A resposta proposta

[ARCH-001](../architecture/diagrams/README.md) distingue seis entidades: pessoa → vontade e intenções → poderes e limites → representantes → ações → resultado e confirmação. A verificação do resultado retorna ao ciclo de controle, e a pessoa mantém o direito de alterar as regras e encerrar a delegação.

Uma intenção não equivale à autorização para usar qualquer meio de alcançar o objetivo. Uma suposição do representante não equivale a consentimento. A possibilidade técnica de uma ação não cria poderes. Um representante pode ser uma pessoa, uma organização, um componente de software ou um sistema híbrido.

Uma interface de confiança é a forma de relação com os representantes escolhida pela pessoa. Ela pode incluir vários canais e um intermediário humano. O protocolo não exige um único aplicativo nem uma IA obrigatória.

O diagrama contextual anterior foi preservado no histórico de diagramas. Nenhum diagrama garante a automação de qualquer interação ou a criação de poderes jurídicos.

## 4. O mandato como conceito central

A pergunta central do projeto é: **o que exatamente a pessoa autorizou o representante a fazer em seu nome?** As palavras «consentimento» e «controle» serão vazias enquanto não for possível responder a essa pergunta em uma situação concreta.

Propõe-se descrever cada mandato significativo por meio de sete perguntas:

| Pergunta | O que é preciso apurar |
| --- | --- |
| Objetivo | Que resultado a pessoa deseja? |
| Objeto | A quais relações, dados e ações o mandato se refere? |
| Limite | O que é proibido ou exige uma decisão separada da pessoa? |
| Prazo e revogação | Durante qual período e em quais condições o mandato é válido e como encerrá-lo? |
| Fundamentação | Quais informações e regras são usadas? |
| Prestação de contas | Como a pessoa saberá da ação, do resultado e de um erro? |
| Outras pessoas | Os direitos e interesses de quem podem ser afetados? |

Esta é uma **estrutura para pesquisa**, não um formato de dados acordado nem uma forma jurídica universal. É preciso examinar separadamente quais mandatos são admissíveis em diferentes circunstâncias, como a vontade pessoal é confirmada, o que acontece em caso de disputa e quando a própria pessoa deve tomar a decisão.

## 5. Três situações para testar a ideia

### Contato desnecessário

Um banco oferece um novo produto à pessoa. A pessoa definiu antecipadamente quais ofertas quer ver. No modelo proposto, a implementação de SUI pode verificar o contato e não interrompê-la se a oferta não corresponder a essas regras. Ao mesmo tempo, a pessoa deve ter acesso ao histórico de contatos filtrados e à possibilidade de alterar a regra. Aqui são verificadas a liberdade de atenção, a transparência da filtragem e a ausência de interesse comercial oculto por parte de SUI.

### Exigência obrigatória

Um órgão público ou outra parte apresenta uma exigência que não pode ser simplesmente ignorada. A implementação de SUI pode ajudar a verificar a origem, o prazo, o conteúdo e as opções de resposta disponíveis. Se a questão exigir uma decisão pessoal ou não puder ser delegada juridicamente, o representante entra em contato com a pessoa. Aqui são verificados os limites da representação: o sistema não deve apresentar um silêncio conveniente como cumprimento legal de uma obrigação.

### Uma tarefa cotidiana no mundo físico

A pessoa quer organizar uma reforma em casa ou um encontro com outra pessoa, sem gastar tempo trocando mensagens com uma dezena de prestadores de serviços e conciliando horários. Uma implementação de SUI pode ajudar a comparar ofertas e fazer acordos dentro dos limites do mandato. Um acordo que afete dinheiro, segurança, acesso à moradia ou a liberdade de outra pessoa exige limites definidos separadamente. Este exemplo mostra por que SUI não pode ser reduzido ao «mundo digital».

Essas situações não comprovam a viabilidade de SUI. Elas fornecem material para verificar onde passa o limite útil da automação e onde é necessária a participação da pessoa.

## 6. Critérios para avaliar soluções

Cada proposta para o SUI deve responder à pergunta da discussão inicial: **que liberdade ela proporciona à pessoa?** Para a comparação conceitual, são propostos os seguintes critérios:

- **Vida liberada:** há redução do tempo e da atenção que a pessoa despende desnecessariamente?
- **Preservação da vontade:** a pessoa pode compreender, alterar e revogar o mandato?
- **Prestação de contas:** os fundamentos, as ações, os resultados e os erros são visíveis?
- **Independência:** é possível substituir o desenvolvedor, o operador, o modelo e a infraestrutura sem perder o controle?
- **Respeito aos outros:** a liberdade de uma pessoa não se transforma em coerção ou prejuízo para outra?
- **Reprodutibilidade:** uma pessoa ou comunidade poderá, no futuro, implantar e manter de forma independente uma implementação do SUI?

Os indicadores e as formas de medição ainda precisam ser desenvolvidos. O simples aumento do número de ações realizadas ou do tempo passado na interface não será evidência suficiente de sucesso: o [manifesto](../manifesto/MANIFESTO.ru.md) propõe avaliar a vida liberada.

## 7. Abertura, resiliência e limites da promessa

O SUI é concebido como aberto e descentralizado: sem um operador central, uma nuvem, um fornecedor de modelo ou um autor insubstituível obrigatórios. A possibilidade de reprodução independente é importante tanto para a liberdade da pessoa quanto para a resiliência da ideia.

O desenvolvimento é realizado em um GitLab privado. As condições de distribuição da edição publicada estão indicadas na [política de licenciamento](../LICENSING.md) e em [LICENSE](../../../LICENSE). As regras de governança continuam sendo uma questão em aberto. Enquanto não houver uma implementação e um modelo de operação comprovado, não se pode afirmar que a independência prometida já foi alcançada.

Uma limitação adicional: o SUI não pode eliminar as obrigações da pessoa, os direitos de terceiros, os conflitos de interesses e os erros do mundo. Sua tarefa é oferecer à pessoa uma representação mais forte e compreensível, sem se apropriar de sua vontade.

## 8. O que é necessário decidir antes da especificação técnica

1. Descrever os tipos de mandato e os limites da revogação em algumas situações reais.
2. Esclarecer quando uma ação afeta os direitos de outra pessoa e quem tem o direito de contestá-la.
3. Analisar as ameaças: abuso por parte do representante, substituição da vontade, vazamento de informações, dependência do operador e falsa confiança no resultado.
4. Verificar quais ações podem ser efetivamente delegadas em diferentes contextos jurídicos e sociais.
5. Definir as regras de desenvolvimento do projeto e de verificação dos direitos sobre o futuro código de software e as dependências, conforme a [política de licenciamento](../LICENSING.md).
6. Somente depois disso comparar as opções técnicas e registrar a escolha em um ADR.

A lista detalhada de questões está no [registro de questões em aberto](../docs/open-questions.md). O próximo trabalho útil é tomar uma situação da vida real e acompanhá-la desde a vontade da pessoa até o resultado externo, identificando cada mandato, confirmação, risco, direito de outra pessoa e possibilidade de revogação.

## 9. Status e convite à discussão

Este white paper é a primeira ligação entre o manifesto e as futuras pesquisas e soluções. **As premissas** aqui foram extraídas do manifesto e do esquema conceitual; os cenários, as questões sobre mandatos e os critérios de avaliação são propostos para discussão. A definição do SUI como protocolo aberto foi adotada no ADR-0001. As normas detalhadas dos RFCs permanecem em Draft; este texto não determina a stack, o status jurídico do representante nem os mecanismos de governança.

O objetivo da discussão não é tornar o documento convincente a qualquer custo. É descobrir onde a ideia do SUI dá liberdade real à pessoa, onde cria novas dependências e o que precisa ser alterado antes de construir o sistema.
