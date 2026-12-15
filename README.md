# JARVIS

Offline-first Android personal assistant (Kotlin, Jetpack Compose).

## Status
- Starter skeleton: Compose chat UI, orchestrator, prompt builder.
- The local model adapter (`ai/LlamaCppLocalLlm.kt`) is a placeholder. Integrate the
  llama.cpp Android example first (see project guide, section 7).
- Other modules are stubs marked with the phase they belong to.

## Setup
1. Open this folder in Android Studio (Hedgehog or newer).
2. Let Gradle sync, then run on the device.
3. Download a Qwen3 1.7B Q4_K_M GGUF model separately. Do not commit it.

## Safety
Voice matching is not used as the only security check. Sensitive actions require confirmation.
