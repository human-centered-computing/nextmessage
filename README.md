[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextMessage

[Workflow and acceptance checks](docs/WORKFLOW.md)

> This public documentation repository is based on the Framework specification. Implementation, release and operational readiness require separate review. The original Framework material and history are preserved.
>
> [Source specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextMessage/README.md) · [Planning and analysis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextMessage)

> **README language standard:** English is canonical and the fallback. The eight README translations can be selected above. [HCC policy](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Repository and module dependencies

- **Independent product repository:** [NextMessage](https://github.com/human-centered-computing/nextmessage)
- [Framework repository catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**Related modules and repositories (design references; not proof of runtime integration):**

- [NextID](https://github.com/human-centered-computing/nextid) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)
- [NextOrg](https://github.com/human-centered-computing/nextorg) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextOrg/README.md)
- [NextNotify](https://github.com/human-centered-computing/nextnotify) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextNotify/README.md)

## Purpose

NextMessage is the NextLife application workspace for in-platform messaging, conversations, and communication services.

## Design and acceptance criteria (proposed)

Specify sender and recipient authorization, conversation access, retention, delivery status and user control over communications.

## Architecture

Application-specific configuration, interfaces, and integrations belong here. Shared open-source Core components should remain independently versioned and be referenced through the central [Core catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md), rather than copied into this module.

## Existing work

The personal NextLife repository contains an [existing NextMessage app workspace](https://github.com/muratdelen/NextLife/tree/main/apps/NextMessage). It is a reference for later assessment and migration; **its source code and configuration have not been copied here**. Review dependencies, licenses, privacy, and secrets before any migration.

**Status:** Documentation scaffold only; this repository does not yet contain the migrated application implementation.
