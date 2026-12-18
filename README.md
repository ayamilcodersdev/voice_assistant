# Voice Assistant Prototype

![Stack](https://img.shields.io/badge/Stack-Python-0552df?style=flat-square) ![Project type](https://img.shields.io/badge/Project%20type-Desktop%20prototype-0f3cb0?style=flat-square)

[Walkthrough](#step-by-step-walkthrough) · [Project map](#project-map) · [Scope](#scope-and-limitations)

---

A Python prototype that separates voice interaction, assistant logic, and desktop actions.

- `main.py`: application entry point.
- `assistant.py` and `brain.py`: assistant orchestration and logic.
- `voice_engine.py` and `language_manager.py`: voice and language components.
- `memory_manager.py`: memory handling.

This is an experimental desktop project. Review its permissions, microphone use, local data, and OS interactions before testing. No release build or OS compatibility is verified.


## Step-by-step walkthrough

1. Read `main.py` and `assistant.py` to identify the entry point and orchestration.
2. Review the hardware, microphone and OS requirements in the source for your environment.
3. Inspect local data handling and desktop integrations before testing; use a disposable profile with sample input.
4. Test voice input and output separately from any desktop action, and record OS and permission behavior in an issue if needed.

## Project map

| Path | Role |
| --- | --- |
| `main.py` | Entry point |
| `assistant.py` | Assistant orchestration |
| `voice_engine.py` | Voice input and output components |
| `language_manager.py` | Language handling |
| `memory_manager.py` | Local memory handling |

## Scope and limitations

> [!NOTE]
> No verified installer, release build, or cross-platform support is claimed.
