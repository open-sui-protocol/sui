[Русский](../../../whitepaper/WHITEPAPER.ru.md) · [English](../../en/whitepaper/WHITEPAPER.ru.md) · [简体中文](../../zh-Hans/whitepaper/WHITEPAPER.ru.md) · [العربية](../../ar/whitepaper/WHITEPAPER.ru.md) · [Español](WHITEPAPER.ru.md) · [Português](../../pt-BR/whitepaper/WHITEPAPER.ru.md) · [Français](../../fr/whitepaper/WHITEPAPER.ru.md)

# SUI: protocolo abierto de soberanía personal

**Libro blanco conceptual · borrador v0.2 · 18 de noviembre de 2026**

> Este documento explica qué problema resuelve SUI, cómo se propone distribuir las facultades y qué queda por verificar. Desarrolla el [manifiesto SUI v0.1](../manifesto/MANIFESTO.ru.md), sin sustituirlo. Los escenarios descritos y el modelo de mandato son propuestas para el debate, no una especificación de un sistema en funcionamiento, un dictamen jurídico ni decisiones técnicas adoptadas.

La base de la definición actual es [ADR-0001](../architecture/decisions/0001-protocol-identity.md). [SUI-RFC-0001](../rfc/SUI-RFC-0001.ru.md) introduce el marco conceptual y los requisitos normativos propuestos; su estado es Draft.

SUI describe las relaciones y las facultades con independencia de las tecnologías. AI, Paperclip, una LLM específica, un operador o nuestra infraestructura no son condiciones obligatorias. Una implementación puede incluir representantes humanos, organizaciones y medios de software. En las situaciones descritas a continuación, los representantes y las implementaciones del protocolo ejecutan las acciones.

## 1. Tesis

La persona vive en un mundo donde, para realizar una acción sencilla, debe aprender a manejar numerosas interfaces ajenas, seguir los procedimientos de organizaciones, estar atenta a las condiciones y demostrar una y otra vez su derecho a actuar en sus propios intereses. El precio de esta organización del mundo se paga en tiempo, atención y dependencia de intermediarios.

SUI propone otro punto de partida: **la persona es el fin y la fuente de las facultades; los sistemas y representantes sirven a los objetivos que ella elige**. La persona debe poder establecer sus propias reglas de interacción con el mundo y encomendar parte del trabajo a una infraestructura de confianza, conservando el derecho a comprender, limitar, revocar y verificar el mandato.

Aquí, «mundo» significa más que internet. Incluye bancos e instituciones públicas, empleadores y empresas, servicios y comunidades, otras personas y las circunstancias físicas de la vida cotidiana. Una interfaz digital puede ayudar en estas relaciones, pero no determina su sentido.

## 2. El problema: asimetría de atención y facultades

Cada organización externa optimiza sus propios procesos y ofrece a la persona su propio recorrido: una cuenta, una aplicación, un formulario, una notificación, una fila, un contrato. Por separado, cada recorrido puede parecer razonable. En conjunto, trasladan a la persona el trabajo de conciliar todos estos sistemas con su vida.

La persona suele tener un derecho formal a elegir, pero paga un alto precio práctico para ejercerlo: informarse, comparar, rechazar, demostrar, impugnar. La automatización de la parte externa aumenta el número de comunicaciones y la velocidad de las exigencias; la persona aún tiene que responder manualmente. Incluso un asistente útil puede aumentar la dependencia si controla el acceso a los datos, oculta las reglas o comienza a optimizar la participación en lugar de atender a los intereses de su titular.

En la dimensión digital de este problema, [W3C describe la asimetría de la automatización](https://www.w3.org/TR/privacy-principles/): una organización puede recopilar y procesar información automáticamente, mientras que la persona debe proteger sus intereses de forma manual. Los [principios éticos de W3C](https://www.w3.org/TR/ethical-web-principles/) también sitúan en primer plano la dignidad y la autonomía de la persona en la web. Para SUI, estas son observaciones relacionadas y útiles; el propósito del proyecto abarca un mundo más amplio.

SUI parte de una hipótesis verificable: si la persona dispone de su propia infraestructura de representación sujeta a rendición de cuentas, será posible eliminar o delegar parte de las interacciones innecesarias sin perder el control. Esta hipótesis debe ponerse a prueba en relaciones reales, no aceptarse por fe.

## 3. La respuesta propuesta

[ARCH-001](../architecture/diagrams/README.md) distingue seis entidades: persona → voluntad e intenciones → facultades y límites → representantes → acciones → resultado y confirmación. La verificación del resultado vuelve al circuito de control, y la persona conserva el derecho a cambiar las reglas y poner fin a la delegación.

Una intención no equivale a la autorización de cualquier medio para alcanzar un objetivo. Una suposición del representante no equivale al consentimiento. La posibilidad técnica de actuar no crea facultades. Un representante puede ser una persona, una organización, un componente de software o un sistema híbrido.

Una interfaz de confianza es el medio elegido por la persona para relacionarse con sus representantes. Puede incluir varios canales y un intermediario humano. El protocolo no exige una aplicación única ni el uso obligatorio de AI.

El diagrama contextual anterior se conserva en el historial de diagramas. Ningún diagrama garantiza la automatización de cualquier interacción ni la creación de facultades jurídicas.

## 4. El mandato como concepto central

La pregunta clave del proyecto es: **¿qué ha autorizado exactamente la persona a hacer al representante en su nombre?** Las palabras «consentimiento» y «control» estarán vacías de contenido mientras no se pueda responder a esta pregunta en una situación concreta.

Se propone describir cada mandato significativo mediante siete preguntas:

| Pregunta | Qué se necesita determinar |
| --- | --- |
| Objetivo | ¿Qué resultado desea la persona? |
| Objeto | ¿A qué relaciones, datos y acciones se refiere el mandato? |
| Límite | ¿Qué está prohibido o requiere una decisión separada de la persona? |
| Plazo y revocación | ¿Durante qué período y en qué condiciones está vigente el mandato y cómo se pone fin a él? |
| Fundamento | ¿Qué información y reglas se utilizan? |
| Rendición de cuentas | ¿Cómo se entera la persona de la acción, el resultado y el error? |
| Otras personas | ¿Qué derechos e intereses de otras personas pueden verse afectados? |

Este es un **marco de investigación**, no un formato de datos acordado ni una forma jurídica universal. Es necesario examinar por separado qué mandatos son admisibles en distintas circunstancias, cómo se confirma la voluntad personal, qué sucede en caso de disputa y cuándo debe tomar la decisión la propia persona.

## 5. Tres situaciones para poner a prueba la idea

### Una comunicación innecesaria

Un banco ofrece a una persona un producto nuevo. La persona ha definido de antemano qué ofertas desea ver. En el modelo propuesto, una Implementación de SUI puede revisar la comunicación y no interrumpir a la persona si la oferta no cumple estas reglas. Al mismo tiempo, la persona debe tener acceso al historial de comunicaciones filtradas y a la posibilidad de cambiar la regla. Aquí se ponen a prueba la libertad de atención, la transparencia del filtrado y la ausencia de intereses comerciales ocultos de SUI.

### Un requerimiento obligatorio

Un organismo público u otra parte presenta un requerimiento que no se puede simplemente ignorar. Una Implementación de SUI puede ayudar a verificar la fuente, el plazo, el contenido y las opciones de respuesta disponibles. Si el asunto requiere una decisión personal o legalmente no puede delegarse, el representante se dirige a la persona. Aquí se ponen a prueba los límites de la representación: el sistema no debe presentar un silencio conveniente como cumplimiento legal de una obligación.

### Un asunto cotidiano en el mundo físico

Una persona quiere organizar una reparación en su casa o un encuentro con otra persona, sin dedicar tiempo a intercambiar mensajes con una decena de servicios y coordinar horarios. Una Implementación de SUI puede ayudar a comparar ofertas y llegar a acuerdos dentro de los límites del mandato. Un acuerdo que afecte al dinero, la seguridad, el acceso a la vivienda o la libertad de otra persona requiere límites definidos por separado. Este ejemplo muestra por qué SUI no puede reducirse al «mundo digital».

Estas situaciones no demuestran que SUI sea viable. Proporcionan material para examinar dónde se encuentra un límite útil de la automatización y dónde se requiere la participación de la persona.

## 6. Criterios para evaluar las soluciones

Cada propuesta para SUI debe responder a una pregunta del debate original: **¿qué libertad proporciona a la persona?** Para la comparación conceptual se proponen los siguientes criterios:

- **Vida liberada:** ¿se reduce el tiempo y la atención que la persona dedica innecesariamente?
- **Preservación de la voluntad:** ¿puede la persona comprender, modificar y revocar el mandato?
- **Rendición de cuentas:** ¿son visibles los fundamentos, las acciones, los resultados y los errores?
- **Independencia:** ¿se puede sustituir al desarrollador, al operador, el modelo y la infraestructura sin perder el control?
- **Respeto a los demás:** ¿evita convertir la libertad de una persona en coacción o daño para otra?
- **Reproducibilidad:** ¿podrá una persona o comunidad desplegar y mantener de forma independiente una implementación de SUI en el futuro?

Queda por desarrollar los indicadores y los métodos de medición. El aumento del número de acciones realizadas o del tiempo en la interfaz, por sí solo, no será prueba suficiente de éxito: el [manifiesto](../manifesto/MANIFESTO.ru.md) propone juzgarlo por la vida liberada.

## 7. Apertura, sostenibilidad y límites de la promesa

SUI está concebido como abierto y descentralizado: sin un operador central, una nube, un proveedor de modelos o un autor indispensable que sean obligatorios. La posibilidad de reproducirlo de forma independiente es importante tanto para la libertad de la persona como para la sostenibilidad de la idea.

El desarrollo se lleva a cabo en un GitLab privado. Las condiciones de distribución de la edición publicada se indican en la [política de licencias](../LICENSING.md) y en [LICENSE](../../../LICENSE). Las reglas de gobernanza siguen siendo una cuestión abierta. Mientras no exista una implementación y un modelo de operación comprobado, no se puede afirmar que la independencia prometida ya se haya alcanzado.

Una limitación adicional: SUI no puede eliminar las obligaciones de la persona, los derechos de los demás, los conflictos de intereses ni los errores del mundo. Su tarea es proporcionar a la persona una representación más sólida y comprensible, sin apropiarse de su voluntad.

## 8. Qué es necesario resolver antes de la especificación técnica

1. Describir los tipos de mandatos y los límites de la revocación a partir de varias situaciones reales.
2. Precisar cuándo una acción afecta a los derechos de otra persona y quién tiene derecho a impugnarla.
3. Examinar las amenazas: abuso por parte del representante, suplantación de la voluntad, filtración de información, dependencia del operador y falsa confianza en el resultado.
4. Comprobar qué acciones pueden delegarse realmente en distintos contextos jurídicos y sociales.
5. Definir las reglas de desarrollo del proyecto y la verificación de los derechos sobre el futuro código de software y las dependencias conforme a la [política de licencias](../LICENSING.md).
6. Solo después de esto comparar las opciones técnicas y documentar la elección en un ADR.

La lista detallada de preguntas se encuentra en el [registro de cuestiones abiertas](../docs/open-questions.md). El siguiente trabajo útil consiste en tomar una situación de la vida real y seguirla desde la voluntad de la persona hasta el resultado externo, señalando cada mandato, confirmación, riesgo, derecho de otra persona y posibilidad de revocación.

## 9. Estado e invitación al debate

Este libro blanco es el primer vínculo entre el manifiesto y las futuras investigaciones y soluciones. Las **premisas** aquí se toman del manifiesto y del esquema conceptual; los escenarios, las preguntas sobre el mandato y los criterios de evaluación se proponen para su discusión. La definición de SUI como protocolo abierto se ha adoptado en ADR-0001. Las normas detalladas de los RFC siguen en estado Draft; este texto no elige la pila tecnológica, el estatus jurídico del representante ni los mecanismos de gobernanza.

El objetivo del debate no es hacer que el documento resulte convincente a cualquier precio. Es determinar dónde la idea de SUI aporta libertad real a la persona, dónde crea nuevas dependencias y qué es necesario cambiar antes de construir el sistema.
