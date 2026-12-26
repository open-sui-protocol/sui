[Русский](../../../../architecture/decisions/0001-protocol-identity.md) · [English](../../../en/architecture/decisions/0001-protocol-identity.md) · [简体中文](0001-protocol-identity.md) · [العربية](../../../ar/architecture/decisions/0001-protocol-identity.md) · [Español](../../../es/architecture/decisions/0001-protocol-identity.md) · [Português](../../../pt-BR/architecture/decisions/0001-protocol-identity.md) · [Français](../../../fr/architecture/decisions/0001-protocol-identity.md)

# ADR-0001: SUI 作为开放的个人自主权协议

- **状态：**已采纳
- **日期：**2026-11-18
- **依据：**项目作者在 2026 年 11 月 18 日工作会议上的直接指示；所提供的 SUI-RFC-0001。

## 背景

早期文档将 SUI 描述为代表关系的基础设施。这种表述可能会混淆协议本身与其某个具体实现。为了能够独立复现，需要明确界定项目的主题范围。

## 决议

SUI 是 Open Personal Sovereignty Protocol，即开放的个人自主权协议。它描述权限的来源、意愿的表达、授权委托、同意、执行情况的验证以及撤销授权。其主题范围是人与整个世界的关系。

SUI 不是软件产品，也不属于任何特定实现。AI 不是必要条件。Paperclip、LLM、运营方和项目未来的基础设施均不定义 SUI。个人、集体、商业、本地及其他实现方式均有可能。应当能够在未经原作者许可的情况下创建兼容实现。

## 影响

文档区分协议、实现和个人实例。兼容性要求通过关系和权限的属性来表述。技术决策属于具体实现，除非另行论证其为通用要求。

RFC-0001 的全文仍为 Draft：本决议采纳的是协议的定义及其独立性，而非未来的所有技术机制。许可证尚未选定；必须在公开发布前确保规范的开放性以及独立实现的条件。宣言 v0.1 作为原始历史文本予以保留。

## 验证

所提出的通用要求应当能够在不指定必须使用的 LLM、平台或中央运营方的情况下得到解释。必须允许由人担任代表。兼容性标准和委托主体的集体模型另行制定。

## 关于许可证的历史记录

上文“许可证尚未选定”一语反映的是 2026 年 11 月 18 日的情况。首个版本采用 CC BY 4.0；自 v0.1.1-draft 起，[MITNC-1.0 政策](../../LICENSING.md)生效，同时保留此前授予的权利。本 ADR 对协议的定义和架构原则继续有效。
