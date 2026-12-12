[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextMessage

[Flujo de trabajo y criterios de aceptación (inglés)](docs/WORKFLOW.md)

> Este repositorio público de documentación se basa en la especificación del Framework. La implementación, la publicación y la preparación operativa requieren una revisión por separado. Se conservan el material y el historial originales del Framework.
>
> [Especificación original](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextMessage/README.md) · [Planificación y análisis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextMessage)

> **Estándar de localización:** El inglés es el idioma canónico, predeterminado y de respaldo. El selector ofrece las ocho versiones de la documentación. [Política de HCC](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Dependencias del repositorio y del módulo

- **Repositorio de producto independiente:** [NextMessage](https://github.com/human-centered-computing/nextmessage)
- [Catálogo de repositorios del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**Módulos y repositorios relacionados (referencias de diseño, no pruebas de integración en funcionamiento):**

- [NextID](https://github.com/human-centered-computing/nextid) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)
- [NextOrg](https://github.com/human-centered-computing/nextorg) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextOrg/README.md)
- [NextNotify](https://github.com/human-centered-computing/nextnotify) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextNotify/README.md)

## Propósito

Espacio de NextLife para mensajería interna, conversaciones y servicios de comunicación.

## Diseño y criterios de aceptación (propuesta)

Define la autorización de remitentes y destinatarios, el acceso a las conversaciones, la conservación, el estado de entrega y el control de las comunicaciones por parte del usuario.

## Arquitectura

La configuración, las interfaces y las integraciones específicas de esta aplicación se mantienen aquí. Los componentes compartidos de código abierto de Core deben conservar su versionado independiente y referenciarse mediante el [catálogo central de Core](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) en lugar de copiarse en este módulo.

## Trabajo existente

El repositorio personal NextLife contiene un [espacio de trabajo existente para la aplicación NextMessage](https://github.com/muratdelen/NextLife/tree/main/apps/NextMessage). Sirve de referencia para una evaluación y migración posteriores; **su código fuente y configuración no se han copiado aquí**. Revisa las dependencias, licencias, privacidad y secretos antes de cualquier migración.

**Estado:** Solo estructura documental; este repositorio aún no contiene la implementación migrada de la aplicación.
