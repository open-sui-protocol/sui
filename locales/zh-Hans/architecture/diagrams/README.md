[Русский](../../../../architecture/diagrams/README.md) · [English](../../../en/architecture/diagrams/README.md) · [简体中文](README.md) · [العربية](../../../ar/architecture/diagrams/README.md) · [Español](../../../es/architecture/diagrams/README.md) · [Português](../../../pt-BR/architecture/diagrams/README.md) · [Français](../../../fr/architecture/diagrams/README.md)

# ARCH-001 · 权限的形式化模型

该图属于 [SUI-RFC-0001，第 5.1 节](../../rfc/SUI-RFC-0001.ru.md)。模型状态为 Draft。[Mermaid 源文件](ARCH-001.mmd)。

```mermaid
flowchart TB
    H["HUMAN / PRINCIPAL<br/>人是权限的来源"]
    W["WILL / INTENT<br/>意愿与意图"]
    P["AUTHORITY / POLICY<br/>权限与限制"]
    R["REPRESENTATIVES<br/>代理和其他代表"]
    A["ACTION<br/>在外部世界中获准的行动"]
    E["RESULT / EVIDENCE<br/>结果及其证明"]
    H --> W
    W --> P
    P --> R
    R --> A
    A --> E
    E -.->|"检查与反馈"| H
    H -.->|"修改规则与撤销授权"| P
```

意图、权限和行动彼此不同。箭头不会自动授予权限：行动受有效授权委托的限制。结果检查使控制回路闭合；撤销授权并不意味着自动取消已经采取的行动。

代表可以是人、组织、软件组件或这些形式的组合。AI 并非必需。表达意愿、确认同意和提供证据的方式不依赖于单一平台。

## 图表的来源与历史

- [先前的上下文图 v0.1](ARCH-001-context-v0.1.mmd)：人、可信接口、代表的角色、边界和世界。

当前 RFC 中的 ARCH-001 指权限模型。先前的图以单独的名称保存，以便追溯。它说明代表关系的背景；其模块不要求采用特定的软件结构。
