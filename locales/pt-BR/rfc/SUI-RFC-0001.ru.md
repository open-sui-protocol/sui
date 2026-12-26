[Русский](../../../rfc/SUI-RFC-0001.ru.md) · [English](../../en/rfc/SUI-RFC-0001.ru.md) · [简体中文](../../zh-Hans/rfc/SUI-RFC-0001.ru.md) · [العربية](../../ar/rfc/SUI-RFC-0001.ru.md) · [Español](../../es/rfc/SUI-RFC-0001.ru.md) · [Português](SUI-RFC-0001.ru.md) · [Français](../../fr/rfc/SUI-RFC-0001.ru.md)

# SUI-RFC-0001
## Definição do protocolo aberto de soberania pessoal

**SUI — Open Personal Sovereignty Protocol**

- Status: Draft
- Versão: 0.1
- Data: 2026-11-18
- Categoria: Foundational / Normative
- Idioma original: russo
- Fundamento: SUI Manifesto v0.1

---

# 0. Preâmbulo

A pessoa não é obrigada a servir ao mundo.

A pessoa na sociedade contemporânea interage com uma enorme quantidade de sistemas sociais, econômicos, estatais, tecnológicos e de outros tipos.

A maioria desses sistemas determina por si mesma as regras, interfaces e procedimentos de interação.

Como resultado, a pessoa é obrigada a gastar uma parte considerável da própria vida cuidando de suas relações com instituições e ferramentas que, originalmente, deveriam servir aos seus interesses.

**SUI propõe uma inversão desse modelo.**

Não é a pessoa que se adapta às interfaces do mundo.

O mundo interage com a pessoa por meio da infraestrutura de representação escolhida por ela.

SUI define regras abertas por meio das quais a pessoa pode expressar sua vontade, delegar poderes, proteger interesses, interagir com outros participantes do mundo e controlar os resultados dessa interação.

SUI não é um aplicativo, um serviço comercial, uma inteligência artificial, um sistema operacional ou uma organização.

SUI é um protocolo aberto de soberania pessoal.

Sua finalidade é permitir a criação de sistemas independentes, compatíveis e reproduzíveis, que ajam conforme a vontade da pessoa e em seus interesses.

# 1. Escopo

## 1.1. Objeto do protocolo

SUI define um modelo básico de relações entre:

1. A pessoa.
2. Sua infraestrutura confiável de representação.
3. Representantes delegados.
4. Outras pessoas e seus representantes.
5. Organizações, instituições e sistemas do mundo ao redor.

O protocolo estabelece princípios gerais de:

- expressão da vontade humana;
- formação e verificação de poderes;
- delegação e revogação de poderes;
- representação de interesses;
- iniciação e coordenação de ações;
- proteção da atenção, dos dados e dos recursos;
- registro e verificação de resultados;
- independência e compatibilidade das implementações;
- resolução de contradições entre os interesses dos participantes.

## 1.2. Limites de aplicabilidade

SUI não se limita ao ambiente digital.

As relações da pessoa com quaisquer participantes do mundo podem ser objeto de representação, incluindo interação física, atividade econômica, relações pessoais, procedimentos organizacionais e instituições sociais.

O protocolo descreve as regras de representação, mas não garante a possibilidade de automatizar qualquer interação.

Algumas ações exigem a participação pessoal da pessoa, uma condição jurídica específica do representante ou o cumprimento de procedimentos obrigatórios.

SUI MUST levar em conta essas limitações e MUST NOT apresentar a delegação técnica como a criação automática de poderes jurídicos.

SUI não elimina os direitos de outras pessoas, as normas legais obrigatórias nem a responsabilidade da pessoa por ações que juridicamente continuam sendo suas.

# 2. Disposições fundamentais

## 2.1. Princípio da primazia humana

A pessoa é o sujeito originário em cujo interesse é criada uma instância pessoal de SUI.

Nenhuma implementação de SUI deve tratar a pessoa como recurso para exploração, objeto de monetização oculta ou meio para alcançar objetivos comerciais independentes do operador.

**A pessoa é o principal. SUI é o representante.**

## 2.2. Princípio da autoridade delegada

SUI recebe poderes da pessoa.

O protocolo permite a delegação mais ampla possível de poderes, incluindo a tomada autônoma de decisões, a gestão de recursos e a representação em relações com o mundo exterior.

A extensão da delegação é determinada pela pessoa.

No entanto, a delegação não elimina o direito originário da pessoa de alterá-la ou encerrá-la, nos limites da legislação aplicável e das obrigações já constituídas.

## 2.3. Princípio da ausência de intermediário obrigatório

A existência de SUI não deve exigir um único operador central.

Nenhuma organização deve possuir o direito técnico exclusivo de autorizar a criação, a operação ou o desenvolvimento de instâncias compatíveis.

## 2.4. Princípio da voluntariedade

A pessoa decide por si mesma se usa SUI, quais relações delegar, em qual implementação confiar e até que ponto automatizar sua vida.

Deixar de usar SUI não deve eliminar a possibilidade de obter os dados e documentos pertencentes à pessoa.

## 2.5. Princípio da minimização da interferência

O sucesso de SUI não é medido pelo tempo de interação da pessoa com o sistema.

Sendo iguais as demais condições, SUI SHOULD preferir cenários que liberem a atenção e o tempo da pessoa sem reduzir a qualidade da execução de sua vontade.

## 2.6. Princípio da verificabilidade

Cada ação realizada em nome da pessoa deve ter uma base verificável nos poderes concedidos.

Os resultados de ações relevantes devem poder ser comprovados.

Verificabilidade não significa publicidade obrigatória: as evidências podem ser armazenadas localmente e divulgadas somente na extensão necessária.

# 3. Terminologia normativa

Nas seções normativas, aplicam-se os seguintes significados:

- **MUST** — requisito obrigatório de conformidade com o protocolo.
- **MUST NOT** — proibição obrigatória.
- **SHOULD** — requisito recomendado, cujo descumprimento exige explicação.
- **MAY** — possibilidade permitida e não obrigatória.

Enquanto o documento tiver o status Draft, esses requisitos definem o modelo de compatibilidade proposto e não constituem uma norma internacional aprovada.

# 4. Entidades básicas do protocolo

## 4.1. Human — Pessoa

Pessoa física cujos interesses são representados por uma instância pessoal de SUI.

A pessoa é a fonte originária de poderes no âmbito de sua própria infraestrutura de representação.

A pessoa não é obrigada a ter qualificação técnica, conhecer a estrutura dos agentes ou compreender os protocolos internos de interação.

A implementação MUST possibilitar a expressão da vontade de uma forma acessível à pessoa.

A existência de uma interface técnica não é condição obrigatória para a participação humana.

## 4.2. Principal — Principal

Sujeito em cujo nome e interesse o representante realiza ações.

No modelo pessoal de SUI, o principal originário é a pessoa.

Para cenários corporativos e coletivos, podem existir modelos derivados de principais, definidos em especificações separadas.

Eles MUST NOT substituir o status fundamental da pessoa em seu SUI pessoal.

## 4.3. SUI Instance — Instância de SUI

Implementação independente da infraestrutura de representação de uma pessoa específica.

Uma instância MAY ser composta de vários componentes de software, dispositivos físicos, representantes humanos e serviços distribuídos.

Uma instância MUST manter as propriedades definidas pelo protocolo independentemente da plataforma tecnológica utilizada.

Uma instância não precisa estar permanentemente conectada à rede.

## 4.4. Trusted Interface — Interface confiável

Forma escolhida pela pessoa para interagir com seu SUI.

Ela pode incluir fala, texto, interface gráfica, controles físicos, dispositivos especializados ou um intermediário humano.

A interface confiável é um limite lógico das relações, não necessariamente um único aplicativo.

Diferentes interfaces MAY fornecer acesso a uma mesma instância pessoal.

Todas elas MUST respeitar as regras comuns de poderes.

## 4.5. Intent — Intenção

Expressão de um estado, resultado ou direção de ação desejado pela pessoa.

Exemplo:

«Não quero que este serviço continue cobrando dinheiro de mim».

Uma intenção não contém necessariamente o meio técnico de execução.

SUI MAY escolher por conta própria os meios para alcançar o resultado dentro dos limites de seus poderes.

A intenção, por si só, nem sempre é autorização suficiente para qualquer ação que contribua para alcançar o objetivo.

## 4.6. Will — Vontade

Decisão expressa conscientemente pela pessoa, relevante para a definição dos objetivos, regras ou poderes de SUI.

A vontade pode ser expressa diretamente ou por meio de políticas previamente estabelecidas.

SUI MUST distinguir a vontade expressa de forma confiável, as preferências presumidas e as próprias conclusões dos representantes.

**Uma suposição do sistema sobre o desejo da pessoa não equivale ao seu consentimento.**

## 4.7. Authority — Poder

Direito determinado do representante de agir em uma área estabelecida em nome do principal.

Um poder deve conter ou permitir estabelecer de forma inequívoca:

- a origem;
- o destinatário;
- as ações permitidas;
- as limitações aplicáveis;
- as condições de validade;
- o prazo de validade, se estabelecido;
- a forma de encerramento;
- o método de verificação de autenticidade.

Poderes ilimitados não devem surgir acidentalmente ou em consequência de uma ação ambígua do usuário.

## 4.8. Delegation — Delegação

Procedimento de transferência de determinados poderes a um representante.

A delegação MAY ter vários níveis.

Cada nível subsequente MUST permanecer dentro dos limites dos poderes permitidos pelo nível anterior.

O representante MUST NOT ampliar por conta própria a extensão da autoridade recebida.

## 4.9. Representative — Representante

Pessoa, componente de software, agente ou organização que atua dentro dos limites dos poderes delegados.

Um representante pode ser:

- de software;
- humano;
- organizacional;
- híbrido.

SUI não pressupõe que todo representante seja necessariamente um agente de AI.

## 4.10. Action — Ação

Operação realizada por um representante para concretizar uma intenção ou cumprir um mandato.

Uma ação pode ter consequências informacionais, patrimoniais, jurídicas, físicas ou sociais.

Cada ação MUST ter fundamento em poderes vigentes.

## 4.11. Consent — Consentimento

Autorização expressa de forma confiável pela pessoa para uma determinada ação ou classe de ações.

O consentimento pode ser concedido antecipadamente na forma de uma política.

O silêncio MUST NOT ser interpretado automaticamente como consentimento, salvo se uma disposição em contrário for estabelecida por um procedimento permitido, explicitamente aceito pela pessoa e que não contrarie a legislação aplicável.

O consentimento deve ser distinguível de uma notificação, recomendação ou suposição.

## 4.12. Policy — Política

Conjunto de regras que definem o comportamento permitido de uma instância de SUI e de seus representantes.

Uma política MAY definir:

- limites de autonomia;
- limites de gastos;
- tipos permitidos de interação;
- condições de divulgação de informações;
- necessidade de confirmação;
- prioridades dos interesses;
- níveis de risco permitidos;
- condições para entrar em contato com a pessoa.

As políticas MUST ter uma fonte de poderes identificável.

Em caso de contradições, MUST ser aplicado o procedimento estabelecido de resolução de conflitos, e não uma decisão arbitrária do agente.

## 4.13. Evidence — Evidência

Informação que permite verificar o fundamento, o conteúdo ou o resultado de uma ação.

Evidências podem incluir registros de poderes, confirmações de operações, documentos, mensagens, assinaturas, recibos e outras informações verificáveis.

O formato das evidências é definido em especificações separadas.

## 4.14. Revocation — Revogação de poderes

Procedimento de encerramento de um direito de representação concedido anteriormente.

A implementação MUST prever a revogação de poderes delegados.

A revogação MUST bloquear novas ações que exijam o poder encerrado, depois que ela entrar em vigor no respectivo âmbito de execução.

A revogação não garante o cancelamento automático de operações já realizadas, obrigações constituídas ou ações de organizações externas.

Esses casos exigem resolução separada.

## 4.15. External Party — Parte externa

Qualquer sujeito ou sistema que interaja com a pessoa por meio de seus representantes.

Uma parte externa pode ser uma pessoa, organização, instituição estatal, sistema de software ou outra instância de SUI.

A simples existência de uma parte externa não lhe concede poderes para controlar o SUI pessoal da pessoa.

# 5. Modelo de representação

## 5.1. Modelo inicial

Na configuração pessoal de SUI:

**Pessoa → Vontade → Poderes → Representantes → Ações → Resultados.**

Retorno:

**Resultados → Verificação → Pessoa ou seus representantes autorizados.**

### ARCH-001 · Modelo formal de poderes

```mermaid
flowchart TB
    H["HUMAN / PRINCIPAL<br/>Pessoa — fonte de poderes"]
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

Vontade e intenção, poderes e execução são distintos. As setas mostram relações entre entidades e não significam a conversão automática de intenção em autorização. O resultado retorna ao ciclo de controle; a pessoa mantém o direito de alterar as regras e encerrar a delegação. Este diagrama reflete o modelo da RFC, e não uma tecnologia escolhida.

Este modelo não exige a participação direta da pessoa em cada ação.

O grau de autonomia é determinado pelos poderes delegados e pelas políticas estabelecidas.

## 5.2. Separação entre intenção e execução

A pessoa MAY formular um objetivo sem definir o mecanismo para alcançá-lo.

Os representantes MAY escolher formas adequadas de execução.

No entanto, a forma de execução MUST estar em conformidade com os poderes e as limitações existentes.

A possibilidade técnica de realizar uma ação não é fundamento suficiente para realizá-la.

## 5.3. Controle da execução autônoma

A implementação MAY utilizar agentes autônomos, grupos de agentes e aprovação em várias etapas.

A concordância de vários agentes, por si só, não substitui os poderes concedidos pela pessoa.

A existência de vários modelos ou representantes não comprova que sua decisão esteja correta.

Os mecanismos de execução MUST possibilitar a verificação de que as ações são permitidas, independentemente de afirmações arbitrárias dos próprios executores.

# 6. Relações com o mundo exterior

## 6.1. Princípio da representação

Uma parte externa SHOULD ter a possibilidade de interagir com a pessoa por meio do representante escolhido por ela, se a forma de representação correspondente for permitida.

SUI SHOULD minimizar a necessidade de interação direta da pessoa com sistemas externos.

## 6.2. Comunicações recebidas

SUI MAY receber propostas, exigências, mensagens, solicitações e notificações de partes externas.

O tratamento das comunicações recebidas MUST levar em conta as políticas da pessoa.

Uma parte externa MUST NOT receber poderes para controlar uma instância de SUI apenas mediante a transmissão de informações.

## 6.3. Proteção da atenção

SUI SHOULD possibilitar a filtragem de interações não obrigatórias.

Um prestador de serviços não deve determinar a prioridade de uma comunicação com a pessoa exclusivamente com base em seu próprio interesse comercial.

Notificações e exigências obrigatórias com consequências jurídicas devem ser tratadas levando em conta a legislação aplicável e os interesses da pessoa.

## 6.4. Representação mútua

Duas pessoas MAY interagir por meio de suas próprias instâncias de SUI.

Nenhuma instância tem autoridade sobre a outra apenas porque representa seu proprietário.

As relações entre instâncias são construídas com base no reconhecimento mútuo dos poderes acordados, em acordos voluntários e nas regras aplicáveis.

## 6.5. Conflito de interesses

Os interesses de diferentes pessoas podem entrar em conflito.

SUI não garante que cada pessoa receberá tudo o que deseja.

O protocolo MUST NOT considerar que os interesses de um principal se sobrepõem automaticamente aos direitos de outro.

Os mecanismos de conciliação, arbitragem e resolução de conflitos são definidos em especificações separadas.

# 7. Soberania e independência

## 7.1. Independência da implementação

SUI MUST NOT exigir o uso de um único produto de software, de um provedor de nuvem obrigatório ou de um modelo de AI específico para cumprir o protocolo básico.

## 7.2. Abertura das especificações

As especificações normativas de SUI MUST estar disponíveis publicamente e ser adequadas para implementação independente.

As condições de distribuição devem permitir o estudo e a implementação independentes do protocolo.

A licença específica é definida por uma decisão separada do projeto.

## 7.3. Portabilidade

As implementações compatíveis SHOULD permitir a transferência de dados, políticas e comprovações de poderes entre instâncias independentes.

Os formatos de transferência devem ser abertos.

## 7.4. Ausência de infraestrutura global obrigatória

SUI MUST NOT exigir a existência de um registro global único, blockchain, centro de identificação ou servidor de coordenação.

Implementações individuais MAY usar mecanismos semelhantes, desde que eles não se tornem uma condição obrigatória para a existência do protocolo.

## 7.5. Continuidade da existência

O encerramento das atividades da equipe original de desenvolvimento MUST NOT privar as implementações independentes da capacidade técnica de continuar funcionando.

O protocolo SHOULD ser projetado levando em conta um ciclo de vida longo e a possibilidade de desenvolvimento independente.

# 8. Segurança e responsabilidade

## 8.1. Modelo básico de ameaças

SUI considera, no mínimo, as seguintes classes de ameaças:

- comprometimento de representantes;
- falsificação de intenções e poderes;
- interpretação equivocada da vontade humana;
- ações não autorizadas;
- delegação excessiva;
- influência oculta de partes externas;
- vazamento de informações pessoais;
- dependência de operadores externos;
- perda da possibilidade de revogação de poderes;
- conduta de má-fé dos participantes;
- erros na tomada autônoma de decisões.

## 8.2. Limitação de poderes

Os representantes MUST agir dentro dos limites dos poderes concedidos.

Comandos provenientes de documentos externos, mensagens, páginas da web ou outras fontes não confiáveis MUST NOT ser considerados poderes concedidos pelo principal.

## 8.3. Responsabilidade

A execução técnica de uma ação por um agente não elimina a necessidade de determinar a responsabilidade pelas consequências.

As implementações SHOULD possibilitar a identificação de:

- quem concedeu o poder;
- quem iniciou a ação;
- quem tomou a decisão;
- quem executou a operação;
- qual resultado foi obtido.

A responsabilidade jurídica é determinada pelo direito aplicável, pelos contratos e pelas circunstâncias do caso concreto.

## 8.4. Proteção contra o próprio SUI

A implementação MUST prever um mecanismo de interrupção da execução autônoma que não dependa do consentimento do agente cujos poderes estão sendo encerrados.

A segurança desse mecanismo não deve depender exclusivamente de promessas de um modelo de IA de cumprir o comando de parada.

# 9. Conformidade com o protocolo

SUI admite múltiplas implementações independentes.

Uma implementação não se torna compatível apenas por usar o nome SUI ou publicar o código-fonte.

A compatibilidade é determinada pelo cumprimento dos requisitos normativos das especificações aprovadas.

Como este RFC tem status Draft, o procedimento formal de certificação de conformidade ainda não foi definido.

Até que ele exista, os desenvolvedores MAY indicar que sua implementação se baseia nos princípios de SUI, mas não devem alegar ter obtido uma certificação oficial inexistente.

# 10. O que SUI não é

SUI não é:

1. Um sistema operacional universal obrigatório.
2. Um único assistente de IA para todas as pessoas.
3. Uma plataforma centralizada de gestão da pessoa.
4. Uma assinatura comercial como forma obrigatória de participação.
5. Um meio de liberação automática de obrigações legais.
6. Um mecanismo que concede a uma pessoa poder sobre outras.
7. Uma organização com monopólio sobre a representação.
8. Um substituto obrigatório das relações humanas diretas.
9. Uma fonte autônoma de poderes jurídicos.
10. Uma garantia de segurança absoluta, infalibilidade ou independência das condições físicas do mundo.

# 11. Questões em aberto

Este RFC não toma decisões definitivas sobre as seguintes questões:

**OQ-001. Identidade do principal.** Como confirmar que os poderes partem de uma pessoa específica sem criar um sistema centralizado de identificação?

**OQ-002. Abrangência da delegação.** Quais formas de delegação da maior amplitude possível são admissíveis e como expressá-las sem ambiguidades?

**OQ-003. Verificação da vontade.** Como distinguir uma decisão consciente de um erro, coerção, manipulação ou interpretação imprecisa?

**OQ-004. Revogação de poderes.** Como garantir o encerramento da delegação em sistemas autônomos e temporariamente inacessíveis?

**OQ-005. Evidências.** Como produzir evidências verificáveis das ações sem criar um sistema de vigilância total?

**OQ-006. Conflitos.** Como coordenar as ações de instâncias SUI independentes quando os interesses dos principais forem incompatíveis?

**OQ-007. Representação no mundo físico.** Como integrar representantes humanos e ações físicas ao modelo geral de poderes?

**OQ-008. Compatibilidade jurídica.** Como adaptar os mecanismos de representação a diferentes sistemas jurídicos?

**OQ-009. Resistência à dependência.** Como identificar e prevenir o surgimento de componentes de infraestrutura insubstituíveis?

**OQ-010. Compatibilidade das implementações.** Como definir um conjunto mínimo verificável de requisitos para uma implementação compatível com SUI?

**OQ-011. Erros dos representantes.** Como distribuir a responsabilidade e garantir a recuperação após ações indevidas ou equivocadas?

**OQ-012. Acessibilidade.** Como tornar a soberania pessoal efetivamente acessível a pessoas sem qualificação técnica e sem recursos financeiros significativos?

# 12. Desenvolvimento futuro do padrão

Este RFC estabelece a base conceitual inicial de SUI.

Documentos posteriores devem definir separadamente:

- a declaração dos direitos da pessoa em SUI;
- o modelo de identidade e poderes;
- o protocolo de delegação;
- o protocolo de revogação de poderes;
- o modelo de interação entre instâncias independentes;
- o mecanismo de evidências;
- o modelo de segurança;
- os formatos de portabilidade;
- os critérios de conformidade;
- os princípios de governança do desenvolvimento do padrão aberto.

Nenhum desses documentos deve pressupor a existência obrigatória de um modelo de IA, framework de agentes ou operador comercial específico.

---

# Disposição final

SUI não existe para governar a pessoa.

SUI existe para que a pessoa possa governar suas próprias relações com o mundo, sem ser obrigada a executar pessoalmente cada operação necessária para isso.

A pessoa pode delegar ao sistema praticamente todas as atividades cotidianas.

Pode reservar para si cada decisão.

Pode alterar a forma escolhida de organização.

Pode deixar de usar o sistema.

**A pessoa determina o grau de delegação. A fonte dos poderes permanece com a pessoa.**

SUI não exige que o mundo reconheça sua filosofia.

Ele oferece uma forma aberta e reproduzível de agir de acordo com ela.

**SUI — A pessoa não é obrigada a servir ao mundo.**

*Sui juris. Em seu próprio direito.*
