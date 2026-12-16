# SOFIA — Personal Intelligence for macOS

**Independent personal project · In active development · Not publicly released**

SOFIA is a native macOS application designed to unify calendars, tasks and digital sources, helping users plan their time realistically while retaining control over AI-assisted actions.

![SOFIA home interface](images/inicio.jpg)

## Product preview

| Calendar | Tasks |
| --- | --- |
| ![Calendar](images/calendario.jpg) | ![Tasks](images/tareas.jpg) |

![Assistant interface](images/asistente.jpg)

*Development interface previews with synthetic example data. The design is evolving.*

## Architecture

```mermaid
flowchart TD
    UI[SwiftUI] --> A[Assistant and action policy]
    S[Read-only external sources] --> D[Local SQLite store]
    A --> L[Interchangeable LLM provider]
    A --> P[Deterministic planner]
    A --> D
    P --> D
    K[macOS Keychain] --> S
```

Conceptual overview, not a complete implementation diagram.

## Security and privacy design

- Local-first persistence using SQLite and GRDB.
- Credentials stored in macOS Keychain.
- Read-only external integrations where appropriate.
- Separation of untrusted source content from assistant instructions, with prompt-injection regression tests described in the project documentation.
- Policy-based actions: automatic, propose, confirm or prohibit, with audit and undo mechanisms.
- Deterministic scheduling separated from LLM interpretation; relevant context may be sent to the configured AI provider.

These are documented design and implementation goals, not an independent security certification.

## Development status

| Component | Status according to project documentation |
| --- | --- |
| Core calendar, tasks and action system | Implemented |
| Deterministic planner | Implemented |
| Tool-enabled assistant | Implemented |
| External sources | Integration testing |
| Visual identity | In progress |
| User knowledge and personalisation | Planned |

## Technology

Swift 6, SwiftUI, SQLite, GRDB.swift, EventKit, iCal, IMAP and interchangeable LLM providers.

## Source code

The source repository remains private. This public case study contains only an authorised overview and interface previews. No private source code or credentials are published.

[Back to portfolio](../../README.md)
