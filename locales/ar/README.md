<div dir="rtl" lang="ar">

<span dir="ltr">[Русский](../../README.md) · [English](../en/README.md) · [简体中文](../zh-Hans/README.md) · [العربية](README.md) · [Español](../es/README.md) · [Português](../pt-BR/README.md) · [Français](../fr/README.md)</span>

# SUI

[عن الترجمات](docs/localization.md) · [القاموس](docs/terminology.md)

**SUI · v0.1.3-draft**

**بروتوكول مفتوح للسيادة الشخصية**

**Open Personal Sovereignty Protocol**

*Sui juris · في حقه الخاص.*

**الإنسان غير ملزم بخدمة العالم.**

يصف SUI علاقات الإنسان بالعالم كله: مصدر الصلاحيات، والتعبير عن الإرادة، والتفويض، وتأكيد الموافقة، والتحقق من التنفيذ، وسحب الصلاحيات. وهو بروتوكول مفتوح يتيح تعدد التطبيقات المستقلة.

يمكن للذكاء الاصطناعي الشخصي، والبنية التحتية للوكلاء، ونظام التمثيل الجماعي، والخدمة التجارية، والتنصيب المحلي المستقل أن تطبق SUI. الذكاء الاصطناعي ليس إلزامياً. ولا يحدد أي من Paperclip أو نموذج LLM معين أو البنية التحتية المستقبلية للمشروع ماهية SUI. ويصف RFC الممثلين من البشر والبرمجيات والمؤسسات والممثلين الهجينين.

ينبغي أن يتمكن أي إنسان أو مجتمع من إنشاء تطبيق متوافق دون إذن المؤلفين الأصليين. لا تزال معايير التوافق التفصيلية قيد التطوير؛ ولم تُعتمد شهادة رسمية.

## الوثائق

| الوثيقة | الغرض | الحالة |
| --- | --- | --- |
| [البيان v0.1](manifesto/MANIFESTO.ru.md) | الأساس الفلسفي، النص الأصلي | للنقاش، محفوظ دون تغيير |
| [ADR-0001](architecture/decisions/0001-protocol-identity.md) | تعريف SUI والاستقلال عن التنفيذات | اعتُمد بتوجيه من المؤلف |
| [SUI-RFC-0001](rfc/SUI-RFC-0001.ru.md) | الكيانات والمتطلبات المعيارية المقترحة | Draft v0.1 |
| [الورقة البيضاء](whitepaper/WHITEPAPER.ru.md) | شرح البروتوكول والسيناريوهات ومعايير التحقق | مسودة v0.2 |
| [إعلان الحقوق](philosophy/declaration-of-rights.md) | مقترح بشأن حقوق الإنسان | مشروع للنقاش |
| [ARCH-001](architecture/diagrams/README.md) | نموذج الصلاحيات والتغذية الراجعة | نموذج RFC، Draft |
| [المسائل المفتوحة](docs/open-questions.md) | موضوعات لمزيد من النقاش | مفتوحة |

تتطور [الفلسفة](philosophy) و[العمارة](architecture) و[البروتوكولات](protocols) و[البنية التحتية للتنفيذات](infrastructure) و[إدارة المشروع](governance) و[المجتمع](community) بوصفها أقسامًا منفصلة. انظر [طريقة المشاركة](CONTRIBUTING.md) و[قواعد التوثيق](docs/documentation-rules.md).

## عن الإصدار

يجمع الإصدار الأول الأسس الفلسفية ومشروع إعلان الحقوق ومقترحات المواصفة. وتعبّر صياغة البيان بشأن الشيفرة المفتوحة عن مقصود المؤلف الأصلي. ويحتوي هذا الإصدار على وثائق. الأصيل الوحيد في التمثيل الشخصي هو الإنسان نفسه. وتظل حقوق الآخرين والالتزامات القانونية سارية.

تُقدّم المواد الأصلية لهذا الإصدار بموجب [MITNC-1.0](../../LICENSE) في حدود الحقوق المتاحة. وهو ترخيص يتيح الاطلاع على الشيفرة المصدرية وغير معتمد من OSI. وتبقى حقوق CC BY 4.0 الممنوحة سابقًا وشروط الأطراف الثالثة سارية؛ التفاصيل في [سياسة الترخيص](LICENSING.md). صاحب المبادرة إلى المشروع هو [gavnoff](AUTHORS.md). انظر [الإصدار الجديد](releases/v0.1.1-draft.md) و[الإصدار الأول التاريخي](releases/v0.1.0-draft.md).

[النشأة](HISTORY.md) · [التأليف](AUTHORS.md) · [شروط الاستخدام](LICENSING.md) · [التغييرات](CHANGELOG.md) · [الإبلاغ عن مشكلة أمنية](SECURITY.md).

تُتخذ القرارات التحريرية عبر Merge Request في GitLab خاص. وتُنشر الإصدارات العامة عبر GitHub. وتبقى حالة Draft عند النشر.

## SUI ينضم إلى MITNC

بقرار من المؤسس، ينضم SUI إلى [مبادرة MITNC](https://github.com/the-shop/mitnc) ويعرب عن تضامنه مع الباحثين والمطورين المستقلين. نحن لا نوافق على التفاوت في القيود المفروضة على إمكانات البحث في نماذج Anthropic العامة والداخلية. ففي [بيانها الصادر في 18 ديسمبر 2026](https://www.anthropic.com/news/expanding-safeguards-ai-research)، أعلنت الشركة فرض قيود على أبحاث التدريب المسبق لنماذج LLM للمستخدمين العموميين، وأشارت إلى أن نماذجها البحثية الداخلية لا تخضع لهذه القيود. وتفسّر Anthropic هذا الاختلاف باعتبارات السلامة؛ ويرى SUI أن هذا التفاوت يتعارض مع تكافؤ وصول المجتمع المستقل إلى أدوات البحث.

ردّنا هو اعتماد MITNC للمواد التي يحق لنا التصرف فيها. ولا يسحب هذا القرار حقوق CC BY 4.0 السابقة ولا يغيّر تراخيص الغير. ويظل الإنسان بوصفه مصدر الصلاحيات، والتفويض الطوعي، وسحب الموافقة، والاستقلال عن مقدم بعينه، من أسس SUI.

## SUI joins MITNC

By the founder’s decision, SUI joins the [MITNC initiative](https://github.com/the-shop/mitnc) in solidarity with independent researchers and developers. We oppose the asymmetry between restrictions on Anthropic’s publicly released models and its internal research models. In its [December 18, 2026 announcement](https://www.anthropic.com/news/expanding-safeguards-ai-research), Anthropic announced restrictions on LLM pretraining research for public users while stating that its internal research models do not have these limits. Anthropic cites safety reasons; SUI considers this asymmetry incompatible with equal access to research tools for the independent community.

We respond by adopting MITNC for materials we have the right to license. This does not revoke existing CC BY 4.0 permissions or alter third-party licenses. Human authority, voluntary delegation, revocable consent, and independence from any particular provider remain SUI’s foundations.

</div>
