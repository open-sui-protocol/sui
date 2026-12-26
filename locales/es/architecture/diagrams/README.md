[Русский](../../../../architecture/diagrams/README.md) · [English](../../../en/architecture/diagrams/README.md) · [简体中文](../../../zh-Hans/architecture/diagrams/README.md) · [العربية](../../../ar/architecture/diagrams/README.md) · [Español](README.md) · [Português](../../../pt-BR/architecture/diagrams/README.md) · [Français](../../../fr/architecture/diagrams/README.md)

# ARCH-001 · Modelo formal de facultades

El diagrama forma parte de [SUI-RFC-0001, sección 5.1](../../rfc/SUI-RFC-0001.ru.md). El estado del modelo es Draft. [Fuente Mermaid](ARCH-001.mmd).

```mermaid
flowchart TB
    H["HUMAN / PRINCIPAL<br/>La persona es la fuente de las facultades"]
    W["WILL / INTENT<br/>Voluntad e intenciones"]
    P["AUTHORITY / POLICY<br/>Facultades y restricciones"]
    R["REPRESENTATIVES<br/>Agentes y otros representantes"]
    A["ACTION<br/>Acciones permitidas en el mundo exterior"]
    E["RESULT / EVIDENCE<br/>Resultado y su comprobación"]
    H --> W
    W --> P
    P --> R
    R --> A
    A --> E
    E -.->|"Verificación y retroalimentación"| H
    H -.->|"Cambio de reglas y revocación de facultades"| P
```

La intención, la facultad y la acción son distintas. Las flechas no confieren facultades automáticamente: las acciones están limitadas por la delegación vigente. La verificación del resultado cierra el circuito de control; la revocación no implica la anulación automática de las acciones ya realizadas.

Un representante puede ser una persona, una organización, un componente de software o una combinación de estas formas. AI no es obligatoria. Los métodos para expresar la voluntad, confirmar el consentimiento y aportar pruebas no están ligados a una sola plataforma.

## Fuentes e historia de los diagramas

- [Diagrama contextual anterior v0.1](ARCH-001-context-v0.1.mmd): persona, interfaz de confianza, funciones de los representantes, límite y mundo.

La designación ARCH-001 en el RFC actual se refiere al modelo de facultades. El diagrama anterior se conserva con un nombre distinto para mantener la trazabilidad. Ilustra el contexto de la representación; sus bloques no requieren una estructura de software concreta.
