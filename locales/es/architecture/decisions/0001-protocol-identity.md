[Русский](../../../../architecture/decisions/0001-protocol-identity.md) · [English](../../../en/architecture/decisions/0001-protocol-identity.md) · [简体中文](../../../zh-Hans/architecture/decisions/0001-protocol-identity.md) · [العربية](../../../ar/architecture/decisions/0001-protocol-identity.md) · [Español](0001-protocol-identity.md) · [Português](../../../pt-BR/architecture/decisions/0001-protocol-identity.md) · [Français](../../../fr/architecture/decisions/0001-protocol-identity.md)

# ADR-0001: SUI como protocolo abierto de soberanía personal

- **Estado:** aceptado
- **Fecha:** 2026-11-18
- **Fundamento:** indicación directa del autor del proyecto en la sesión de trabajo del 18 de noviembre de 2026; SUI-RFC-0001 proporcionado.

## Contexto

Los primeros documentos describían SUI como una infraestructura de representación. Esta formulación podía confundir el protocolo mismo con una implementación particular. Para permitir su reproducción independiente, es necesario definir explícitamente el objeto del proyecto.

## Decisión

SUI es Open Personal Sovereignty Protocol, un protocolo abierto de soberanía personal. Describe la fuente de las facultades, la expresión de la voluntad, la delegación, el consentimiento, la verificación del cumplimiento y la revocación. Su objeto son las relaciones de la persona con todo el mundo.

SUI no es un producto de software y no pertenece a ninguna implementación concreta. AI no es un requisito obligatorio. Paperclip, LLM, el operador y la futura infraestructura del proyecto no definen SUI. Son posibles implementaciones personales, colectivas, comerciales, locales y de otros tipos. Debe ser posible crear una implementación compatible sin autorización de los autores originales.

## Consecuencias

Los documentos distinguen entre protocolo, implementación e instancia personal. Los requisitos de compatibilidad se formulan mediante las propiedades de las relaciones y las facultades. Las decisiones tecnológicas corresponden a una implementación concreta, salvo que se justifique por separado un requisito general.

El texto completo de RFC-0001 sigue en estado Draft: esta decisión adopta la definición y la independencia del protocolo, no todos los futuros mecanismos técnicos. La licencia aún no se ha elegido; la apertura de las especificaciones y las condiciones para una implementación independiente deben garantizarse antes del lanzamiento público. El manifiesto v0.1 se conserva como texto histórico original.

## Verificación

Un requisito general propuesto debe poder explicarse sin elegir una LLM, una plataforma o un operador central obligatorios. Debe permitirse la existencia de representantes humanos. Los criterios de compatibilidad y los modelos colectivos de principales se desarrollan por separado.

## Nota histórica sobre la licencia

La frase «La licencia aún no se ha elegido» anterior refleja la situación al 18 de noviembre de 2026. La primera versión se adoptó bajo CC BY 4.0; desde v0.1.1-draft se aplica la [política MITNC-1.0](../../LICENSING.md), preservando los derechos concedidos anteriormente. Se mantienen la definición del protocolo y los principios arquitectónicos de este ADR.
