[Русский](../../../docs/documentation-rules.md) · [English](../../en/docs/documentation-rules.md) · [简体中文](../../zh-Hans/docs/documentation-rules.md) · [العربية](../../ar/docs/documentation-rules.md) · [Español](documentation-rules.md) · [Português](../../pt-BR/docs/documentation-rules.md) · [Français](../../fr/docs/documentation-rules.md)

# Normas para mantener la documentación

La documentación es la base de trabajo de SUI y una guía para las decisiones futuras. El formato principal es Markdown; los diagramas se escriben en Mermaid junto al texto explicativo. El idioma de los documentos principales es el ruso. Cuando haya traducciones, deben indicarse explícitamente la versión original y el estado de la traducción.

## Estado de las afirmaciones

Cada texto significativo distingue entre **principio**, **propuesta**, **hipótesis**, **pregunta abierta** y **decisión aceptada**. La ausencia de objeciones no convierte una propuesta en decisión. Las tecnologías, los protocolos, los proveedores, la licencia y los plazos no se declaran elegidos sin una decisión registrada.

## Cómo modificar los documentos

1. Explique a qué libertad de la persona afecta el cambio y por qué es necesario.
2. Indique los documentos afectados y actualice los enlaces, el diagrama y la lista de preguntas abiertas.
3. Para una elección arquitectónica, redacte un ADR: contexto, opciones, decisión, consecuencias y estado.
4. Distinga los hechos y las citas del debate original de la nueva redacción y la interpretación.
5. Conserve el historial de los cambios importantes; no reescriba decisiones anteriores retroactivamente sin indicar que han sido revisadas.

Los documentos deben ser comprensibles para una persona sin conocimientos de la implementación prevista. Cada diagrama cuenta con una explicación textual y cada abreviatura se desarrolla en su primera aparición. Los enlaces utilizan rutas relativas dentro del repositorio.

## Fuente de verdad

El historial del repositorio GitLab en la rama `main` es la fuente de los documentos actuales. Los estados Draft, propuesto y aceptado conservan su significado propio; un commit no constituye la aprobación de un estándar. La carpeta local es una copia de trabajo: antes de comenzar, es necesario obtener los cambios de GitLab y, una vez terminados, enviarlos allí y verificar que los commits coincidan. Las modificaciones locales no guardadas no se consideran parte del estado publicado del proyecto.

El [manifiesto v0.1](../manifesto/MANIFESTO.ru.md) original se conserva sin cambios editoriales. Las nuevas versiones se debaten por separado. Para el diagrama ARCH-001, la fuente editable es el [archivo Mermaid](../architecture/diagrams/ARCH-001.mmd); las imágenes proporcionadas sirven para la comprobación visual, no sustituyen la fuente textual. Los PDF y sitios web, si se crean, se derivarán de los documentos en Git.

## Protocolo e implementaciones

Los requisitos generales de SUI describen relaciones y facultades. Las decisiones tecnológicas de una implementación concreta no se convierten automáticamente en requisitos del protocolo. Distinga entre voluntad, intención, consentimiento, facultad, acción y prueba según Draft RFC-0001.

El RFC Draft contiene normas propuestas. Un ADR registra una decisión concreta aceptada explícitamente. El libro blanco explica la idea; no redefine los requisitos normativos. En cada cambio del RFC, indique la versión, el estado y el fundamento. El original proporcionado se conserva por separado de la versión con el diagrama.
