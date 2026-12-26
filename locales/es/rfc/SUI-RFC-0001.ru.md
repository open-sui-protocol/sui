[Русский](../../../rfc/SUI-RFC-0001.ru.md) · [English](../../en/rfc/SUI-RFC-0001.ru.md) · [简体中文](../../zh-Hans/rfc/SUI-RFC-0001.ru.md) · [العربية](../../ar/rfc/SUI-RFC-0001.ru.md) · [Español](SUI-RFC-0001.ru.md) · [Português](../../pt-BR/rfc/SUI-RFC-0001.ru.md) · [Français](../../fr/rfc/SUI-RFC-0001.ru.md)

# SUI-RFC-0001
## Definición del protocolo abierto de soberanía personal

**SUI — Open Personal Sovereignty Protocol**

- Estado: Draft
- Versión: 0.1
- Fecha: 2026-11-18
- Categoría: Foundational / Normative
- Idioma original: ruso
- Fundamento: SUI Manifesto v0.1

---

# 0. Preámbulo

La persona no está obligada a servir al mundo.

La persona moderna interactúa con una enorme cantidad de sistemas sociales, económicos, estatales, tecnológicos y de otro tipo.

La mayoría de estos sistemas determina por sí misma las reglas, las interfaces y los procedimientos de interacción.

Como resultado, la persona se ve obligada a dedicar una parte considerable de su vida a atender sus relaciones con instituciones y herramientas que originalmente debían servir a sus intereses.

**SUI propone invertir este modelo.**

La persona no se adapta a las interfaces del mundo.

El mundo interactúa con la persona a través de la infraestructura de representación que ella elige.

SUI define reglas abiertas mediante las cuales la persona puede expresar su voluntad, delegar facultades, proteger sus intereses, interactuar con otros participantes del mundo y controlar los resultados de esa interacción.

SUI no es una aplicación, un servicio comercial, una inteligencia artificial, un sistema operativo ni una organización.

SUI es un protocolo abierto de soberanía personal.

Su propósito es hacer posible la creación de sistemas independientes, compatibles y reproducibles que actúen según la voluntad de la persona y en su interés.

# 1. Ámbito de aplicación

## 1.1. Objeto del protocolo

SUI define el modelo básico de relaciones entre:

1. La persona.
2. Su infraestructura de representación de confianza.
3. Los representantes delegados.
4. Otras personas y sus representantes.
5. Las organizaciones, instituciones y sistemas del mundo circundante.

El protocolo establece principios generales para:

- la expresión de la voluntad humana;
- la constitución y verificación de facultades;
- la delegación y revocación de facultades;
- la representación de intereses;
- el inicio y la coordinación de acciones;
- la protección de la atención, los datos y los recursos;
- el registro y la verificación de resultados;
- la independencia y compatibilidad de las implementaciones;
- la resolución de contradicciones entre los intereses de los participantes.

## 1.2. Límites de aplicación

SUI no se limita al entorno digital.

Las relaciones de la persona con cualquier participante del mundo pueden ser objeto de representación, incluidas las interacciones físicas, la actividad económica, las relaciones personales, los procedimientos organizativos y las instituciones sociales.

El protocolo describe las reglas de representación, pero no garantiza la posibilidad de automatizar cualquier interacción.

Algunas acciones requieren la participación personal de la persona, una condición jurídica especial del representante o el cumplimiento de procedimientos obligatorios.

SUI MUST tener en cuenta tales limitaciones y MUST NOT presentar la delegación técnica como si generara automáticamente facultades jurídicas.

SUI no anula los derechos de otras personas, las normas jurídicas obligatorias ni la responsabilidad de la persona por acciones que jurídicamente siguen siendo suyas.

# 2. Disposiciones fundamentales

## 2.1. Principio de primacía humana

La persona es el sujeto original en cuyo interés se crea una instancia personal de SUI.

Ninguna implementación de SUI debe considerar a la persona como un recurso para explotar, un objeto de monetización oculta o un medio para alcanzar objetivos comerciales independientes del operador.

**La persona es el principal. SUI es el representante.**

## 2.2. Principio de autoridad delegada

SUI recibe sus facultades de la persona.

El protocolo permite la delegación de facultades más amplia posible, incluida la toma autónoma de decisiones, la gestión de recursos y la representación en las relaciones con el mundo exterior.

La persona determina el alcance de la delegación.

Sin embargo, la delegación no elimina el derecho original de la persona a modificarla o terminarla dentro de los límites del derecho aplicable y de las obligaciones ya contraídas.

## 2.3. Principio de ausencia de intermediario obligatorio

La existencia de SUI no debe requerir un único operador central.

Ninguna organización debe tener el derecho técnico exclusivo de autorizar la creación, operación o desarrollo de instancias compatibles.

## 2.4. Principio de voluntariedad

La persona decide por sí misma si usa SUI, qué relaciones delega, en qué implementación confía y hasta qué punto automatiza su vida.

Dejar de usar SUI no debe eliminar la posibilidad de obtener los datos y documentos que pertenecen a la persona.

## 2.5. Principio de minimización de la intervención

El éxito de SUI no se mide por el tiempo que la persona interactúa con el sistema.

En igualdad de condiciones, SUI SHOULD dar preferencia a escenarios que liberen la atención y el tiempo de la persona sin reducir la calidad de la ejecución de su voluntad.

## 2.6. Principio de verificabilidad

Cada acción realizada en nombre de la persona debe tener un fundamento verificable en las facultades otorgadas.

Los resultados de las acciones sustanciales deben poder confirmarse.

La verificabilidad no implica publicidad obligatoria: las pruebas pueden almacenarse localmente y divulgarse solo en la medida necesaria.

# 3. Terminología normativa

En las secciones normativas se aplican los siguientes significados:

- **MUST** — requisito obligatorio para la conformidad con el protocolo.
- **MUST NOT** — prohibición obligatoria.
- **SHOULD** — requisito recomendado cuyo incumplimiento requiere una explicación.
- **MAY** — posibilidad permitida y no obligatoria.

Mientras el documento tenga el estado Draft, estos requisitos definen el modelo de compatibilidad propuesto y no constituyen una norma internacional aprobada.

# 4. Entidades básicas del protocolo

## 4.1. Human — Persona

Persona física cuyos intereses representa una instancia personal de SUI.

La persona es la fuente original de facultades dentro de su propia infraestructura de representación.

La persona no está obligada a tener conocimientos técnicos, conocer la estructura de los agentes ni comprender los protocolos internos de interacción.

La implementación MUST permitir que la persona exprese su voluntad de una forma accesible para ella.

La existencia de una interfaz técnica no es una condición obligatoria para la participación humana.

## 4.2. Principal — Principal

Sujeto en cuyo nombre e interés actúa el representante.

En el modelo personal de SUI, el principal original es la persona.

Para escenarios corporativos y colectivos pueden existir modelos derivados de principales, definidos en especificaciones separadas.

Estos MUST NOT sustituir la condición fundamental de la persona en su SUI personal.

## 4.3. SUI Instance — Instancia de SUI

Implementación independiente de la infraestructura de representación de una persona concreta.

Una instancia MAY estar compuesta por múltiples componentes de software, dispositivos físicos, representantes humanos y servicios distribuidos.

Una instancia MUST conservar las propiedades definidas por el protocolo con independencia de la plataforma tecnológica utilizada.

Una instancia no tiene que estar conectada permanentemente a la red.

## 4.4. Trusted Interface — Interfaz de confianza

Medio elegido por la persona para interactuar con su SUI.

Puede incluir voz, texto, una interfaz gráfica, controles físicos, dispositivos especializados o un intermediario humano.

La interfaz de confianza es un límite lógico de la relación, no necesariamente una única aplicación.

Distintas interfaces MAY proporcionar acceso a una misma instancia personal.

Todas ellas MUST cumplir las reglas comunes de facultades.

## 4.5. Intent — Intención

Expresión de un estado, resultado o dirección de acción que la persona desea.

Ejemplo:

«No quiero que este servicio siga cobrándome».

Una intención no contiene necesariamente el método técnico para ejecutarla.

SUI MAY elegir por sí mismo los medios para alcanzar el resultado dentro de los límites de sus facultades.

La intención por sí sola no siempre constituye una autorización suficiente para cualquier acción que contribuya a alcanzar el objetivo.

## 4.6. Will — Voluntad

Decisión expresada conscientemente por la persona que es relevante para determinar los objetivos, las reglas o las facultades de SUI.

La voluntad puede expresarse directamente o mediante políticas establecidas de antemano.

SUI MUST distinguir entre la voluntad expresada de manera fehaciente, las preferencias supuestas y las conclusiones propias de los representantes.

**La suposición del sistema sobre lo que desea la persona no equivale a su consentimiento.**

## 4.7. Authority — Facultad

Derecho determinado de un representante a actuar en un ámbito establecido en nombre del principal.

Una facultad debe contener o permitir establecer de forma inequívoca:

- la fuente;
- el destinatario;
- las acciones permitidas;
- las restricciones aplicables;
- las condiciones de validez;
- el plazo de validez, si se ha establecido;
- la forma de terminación;
- el método de verificación de autenticidad.

Las facultades ilimitadas no deben surgir por accidente ni como consecuencia de una acción ambigua del usuario.

## 4.8. Delegation — Delegación

Procedimiento por el que se transfieren determinadas facultades a un representante.

La delegación MAY tener varios niveles.

Cada nivel posterior MUST mantenerse dentro de las facultades autorizadas por el nivel anterior.

El representante MUST NOT ampliar por sí mismo el alcance de la autoridad recibida.

## 4.9. Representative — Representante

Persona, componente de software, agente u organización que actúa dentro de los límites de las facultades delegadas.

Un representante puede ser:

- de software;
- humano;
- organizacional;
- híbrido.

SUI no presupone que todo representante sea necesariamente un agente de IA.

## 4.10. Action — Acción

Operación realizada por un representante para materializar una intención o cumplir un encargo.

Una acción puede tener consecuencias informativas, patrimoniales, jurídicas, físicas o sociales.

Cada acción MUST tener fundamento en facultades vigentes.

## 4.11. Consent — Consentimiento

Autorización expresada de manera fehaciente por la persona para una acción determinada o una clase de acciones.

El consentimiento puede otorgarse de antemano en forma de política.

El silencio MUST NOT interpretarse automáticamente como consentimiento, salvo que un procedimiento admisible y aceptado expresamente por la persona establezca otra cosa y no contradiga el derecho aplicable.

El consentimiento debe poder distinguirse de una notificación, una recomendación y una suposición.

## 4.12. Policy — Política

Conjunto de reglas que definen el comportamiento permitido de una instancia de SUI y sus representantes.

Una política MAY definir:

- los límites de autonomía;
- los límites de gasto;
- los tipos de interacción permitidos;
- las condiciones de divulgación de información;
- la necesidad de confirmación;
- las prioridades de los intereses;
- los niveles de riesgo permitidos;
- las condiciones para contactar a la persona.

Las políticas MUST tener una fuente de facultades identificable.

En caso de contradicción, MUST aplicarse el procedimiento establecido para resolver conflictos, y no una decisión arbitraria del agente.

## 4.13. Evidence — Prueba

Información que permite verificar el fundamento, el contenido o el resultado de una acción.

Las pruebas pueden ser registros de facultades, confirmaciones de operaciones, documentos, mensajes, firmas, recibos y otros datos verificables.

El formato de las pruebas se define en especificaciones separadas.

## 4.14. Revocation — Revocación de facultades

Procedimiento para poner fin a un derecho de representación otorgado anteriormente.

La implementación MUST prever la revocación de las facultades delegadas.

La revocación MUST bloquear las nuevas acciones que requieran la facultad revocada una vez que haya entrado en vigor en el ámbito de ejecución correspondiente.

La revocación no garantiza la cancelación automática de operaciones ya realizadas, obligaciones contraídas o acciones de organizaciones externas.

Estos casos requieren una resolución separada.

## 4.15. External Party — Parte externa

Cualquier sujeto o sistema que interactúe con la persona a través de sus representantes.

Una parte externa puede ser una persona, una organización, una institución estatal, un sistema de software u otra instancia de SUI.

La mera existencia de una parte externa no le otorga facultades para controlar el SUI personal de la persona.

# 5. Modelo de representación

## 5.1. Modelo original

En la configuración personal de SUI:

**Persona → Voluntad → Facultades → Representantes → Acciones → Resultados.**

Retroalimentación:

**Resultados → Verificación → Persona o sus representantes autorizados.**

### ARCH-001 · Modelo formal de facultades

```mermaid
flowchart TB
    H["HUMAN / PRINCIPAL<br/>Persona — fuente de facultades"]
    W["WILL / INTENT<br/>Voluntad e intenciones"]
    P["AUTHORITY / POLICY<br/>Facultades y restricciones"]
    R["REPRESENTATIVES<br/>Agentes y otros representantes"]
    A["ACTION<br/>Acciones permitidas en el mundo exterior"]
    E["RESULT / EVIDENCE<br/>Resultado y su confirmación"]
    H --> W
    W --> P
    P --> R
    R --> A
    A --> E
    E -.->|"Verificación y retroalimentación"| H
    H -.->|"Modificación de reglas y revocación de facultades"| P
```

La voluntad y la intención, las facultades y la ejecución son conceptos distintos. Las flechas muestran relaciones entre entidades y no implican la transformación automática de una intención en autorización. El resultado vuelve al circuito de control; la persona conserva el derecho a modificar las reglas y poner fin a la delegación. Este esquema refleja el modelo del RFC, no una tecnología elegida.

Este modelo no requiere la participación directa de la persona en cada acción.

El grado de autonomía se determina por las facultades delegadas y las políticas establecidas.

## 5.2. Separación de la intención y la ejecución

La persona MAY formular un objetivo sin definir el mecanismo para alcanzarlo.

Los representantes MAY elegir métodos de ejecución adecuados.

Sin embargo, el método de ejecución MUST ajustarse a las facultades y restricciones existentes.

La posibilidad técnica de realizar una acción no constituye fundamento suficiente para realizarla.

## 5.3. Control de la ejecución autónoma

La implementación MAY utilizar agentes autónomos, grupos de agentes y coordinación en varias etapas.

El acuerdo entre varios agentes por sí solo no sustituye las facultades otorgadas por la persona.

La existencia de varios modelos o representantes no demuestra que su decisión sea correcta.

Los mecanismos de ejecución MUST permitir verificar si las acciones están autorizadas, con independencia de las afirmaciones arbitrarias de quienes las ejecutan.

# 6. Relaciones con el mundo exterior

## 6.1. Principio de representación

Una parte externa SHOULD tener la posibilidad de interactuar con la persona a través del representante elegido por ella, si la forma de representación correspondiente está permitida.

SUI SHOULD minimizar la necesidad de que la persona interactúe directamente con sistemas externos.

## 6.2. Comunicaciones entrantes

SUI MAY recibir propuestas, reclamaciones, mensajes, solicitudes y notificaciones de partes externas.

El tratamiento de las comunicaciones entrantes MUST tener en cuenta las políticas de la persona.

Una parte externa MUST NOT obtener facultades para controlar una instancia de SUI únicamente mediante la transmisión de información.

## 6.3. Protección de la atención

SUI SHOULD ofrecer la posibilidad de filtrar las interacciones no obligatorias.

El proveedor de servicios no debe determinar la prioridad de una comunicación dirigida a la persona basándose exclusivamente en su propio interés comercial.

Las notificaciones obligatorias y las reclamaciones con consecuencias jurídicas deben tratarse teniendo en cuenta el derecho aplicable y los intereses de la persona.

## 6.4. Representación mutua

Dos personas MAY interactuar a través de sus propias instancias de SUI.

En ese caso, ninguna instancia tiene poder sobre la otra por el mero hecho de representar a su titular.

Las relaciones entre instancias se basan en el reconocimiento mutuo de las facultades acordadas, los acuerdos voluntarios y las reglas aplicables.

## 6.5. Conflicto de intereses

Los intereses de distintas personas pueden entrar en conflicto.

SUI no garantiza que cada persona obtenga todo lo que desea.

El protocolo MUST NOT considerar que los intereses de un principal prevalecen automáticamente sobre los derechos de otro.

Los mecanismos de conciliación, arbitraje y resolución de conflictos se definen en especificaciones independientes.

# 7. Soberanía e independencia

## 7.1. Independencia de la implementación

SUI MUST NOT exigir el uso de un único producto de software, un proveedor de nube obligatorio o un modelo de AI específico para cumplir el protocolo básico.

## 7.2. Apertura de las especificaciones

Las especificaciones normativas de SUI MUST estar disponibles públicamente y ser aptas para su implementación independiente.

Las condiciones de distribución deben permitir el estudio y la implementación independientes del protocolo.

La licencia específica se determina mediante una decisión independiente del proyecto.

## 7.3. Portabilidad

Las implementaciones compatibles SHOULD admitir la transferencia de datos, políticas y confirmaciones de facultades entre instancias independientes.

Los formatos de transferencia deben ser abiertos.

## 7.4. Ausencia de infraestructura global obligatoria

SUI MUST NOT exigir la existencia de un registro global único, una cadena de bloques, un centro de identificación o un servidor de coordinación.

Las implementaciones individuales MAY utilizar mecanismos similares, siempre que estos no se conviertan en una condición obligatoria para la existencia del protocolo.

## 7.5. Continuidad de la existencia

El cese de la actividad del equipo original de desarrollo MUST NOT privar a las implementaciones independientes de la posibilidad técnica de seguir funcionando.

El protocolo SHOULD diseñarse teniendo en cuenta un ciclo de vida prolongado y la posibilidad de desarrollo independiente.

# 8. Seguridad y responsabilidad

## 8.1. Modelo básico de amenazas

SUI contempla al menos las siguientes clases de amenazas:

- compromiso de los representantes;
- suplantación de intenciones y facultades;
- interpretación errónea de la voluntad humana;
- acciones no autorizadas;
- delegación excesiva;
- influencia oculta de partes externas;
- filtración de información personal;
- dependencia de operadores externos;
- pérdida de la posibilidad de revocar facultades;
- conducta de mala fe de los participantes;
- errores en la toma autónoma de decisiones.

## 8.2. Limitación de facultades

Los representantes MUST actuar dentro de los límites de las facultades otorgadas.

Las instrucciones procedentes de documentos externos, mensajes, páginas web u otras fuentes no confiables MUST NOT considerarse facultades del principal.

## 8.3. Responsabilidad

La ejecución técnica de una acción por un agente no elimina la necesidad de determinar la responsabilidad por sus consecuencias.

Las implementaciones SHOULD permitir determinar:

- quién otorgó la facultad;
- quién inició la acción;
- quién tomó la decisión;
- quién ejecutó la operación;
- qué resultado se obtuvo.

La responsabilidad jurídica se determina según el derecho aplicable, los contratos y las circunstancias de cada caso.

## 8.4. Protección frente al propio SUI

La implementación MUST prever un mecanismo para detener la ejecución autónoma que no dependa del consentimiento del agente cuyas facultades se extinguen.

La seguridad de este mecanismo no debe depender exclusivamente de las promesas de un modelo de AI de ejecutar la instrucción de parada.

# 9. Conformidad con el protocolo

SUI admite múltiples implementaciones independientes.

Una implementación no se vuelve compatible únicamente por utilizar el nombre SUI o publicar su código fuente.

La compatibilidad se determina por el cumplimiento de los requisitos normativos de las especificaciones aprobadas.

Dado que el presente RFC tiene el estado Draft, aún no se ha definido un procedimiento formal de certificación de conformidad.

Hasta que exista, los desarrolladores MAY indicar que su implementación se basa en los principios de SUI, pero no deben afirmar que han obtenido una certificación oficial inexistente.

# 10. Qué no es SUI

SUI no es:

1. Un sistema operativo universal obligatorio.
2. Un único asistente de AI para todas las personas.
3. Una plataforma centralizada de gestión de la persona.
4. Una suscripción comercial como forma obligatoria de participación.
5. Un medio para quedar exento automáticamente de obligaciones legales.
6. Un mecanismo para otorgar a una persona poder sobre otras.
7. Una organización con monopolio sobre la representación.
8. Un sustituto obligatorio de las relaciones humanas directas.
9. Una fuente autónoma de facultades jurídicas.
10. Una garantía de seguridad absoluta, infalibilidad o independencia de las condiciones físicas del mundo.

# 11. Preguntas abiertas

El presente RFC no adopta decisiones definitivas sobre las siguientes cuestiones:

**OQ-001. Identidad del principal.** ¿Cómo confirmar que las facultades proceden de una persona concreta sin crear un sistema centralizado de identificación?

**OQ-002. Amplitud de la delegación.** ¿Qué formas de delegación de la máxima amplitud son admisibles y cómo expresarlas sin ambigüedad?

**OQ-003. Verificación de la voluntad.** ¿Cómo distinguir una decisión consciente de un error, la coacción, la manipulación o una interpretación imprecisa?

**OQ-004. Revocación de facultades.** ¿Cómo asegurar el cese de la delegación en sistemas autónomos y temporalmente inaccesibles?

**OQ-005. Pruebas.** ¿Cómo generar evidencias verificables de las acciones sin crear un sistema de vigilancia total?

**OQ-006. Conflictos.** ¿Cómo conciliar las acciones de SUI independientes cuando los intereses de sus principales son incompatibles?

**OQ-007. Representación en el mundo físico.** ¿Cómo integrar a representantes humanos y acciones físicas en el modelo general de facultades?

**OQ-008. Compatibilidad jurídica.** ¿Cómo adaptar los mecanismos de representación a distintos sistemas jurídicos?

**OQ-009. Resistencia a la dependencia.** ¿Cómo detectar y prevenir la aparición de componentes de infraestructura insustituibles?

**OQ-010. Compatibilidad de las implementaciones.** ¿Cómo definir el conjunto mínimo verificable de requisitos para una implementación compatible con SUI?

**OQ-011. Errores de los representantes.** ¿Cómo distribuir la responsabilidad y asegurar la recuperación tras acciones indebidas o erróneas?

**OQ-012. Accesibilidad.** ¿Cómo hacer que la soberanía personal sea alcanzable en la práctica para personas sin conocimientos técnicos ni recursos financieros considerables?

# 12. Desarrollo futuro del estándar

El presente RFC establece el marco conceptual inicial de SUI.

Los documentos posteriores deben definir por separado:

- la declaración de derechos de la persona en SUI;
- el modelo de identidad y facultades;
- el protocolo de delegación;
- el protocolo de revocación de facultades;
- el modelo de interacción entre instancias independientes;
- el mecanismo de pruebas;
- el modelo de seguridad;
- los formatos de portabilidad;
- los criterios de conformidad;
- los principios de gobernanza del desarrollo del estándar abierto.

Ninguno de estos documentos debe partir de la existencia obligatoria de un modelo de AI, un framework de agentes o un operador comercial específicos.

---

# Disposición final

SUI no existe para controlar a la persona.

SUI existe para que la persona pueda dirigir sus propias relaciones con el mundo sin estar obligada a ejecutar personalmente cada operación necesaria para ello.

La persona puede delegar en el sistema prácticamente toda su actividad cotidiana.

Puede reservarse cada decisión.

Puede cambiar la forma de organización elegida.

Puede renunciar al sistema.

**La persona determina el grado de delegación. La fuente de las facultades permanece en la persona.**

SUI no exige que el mundo reconozca su filosofía.

Ofrece una forma abierta y reproducible de actuar de acuerdo con ella.

**SUI — La persona no está obligada a servir al mundo.**

*Sui juris. En su propio derecho.*
