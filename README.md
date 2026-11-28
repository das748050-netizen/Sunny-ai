# YESMIN - voice-first AI assistant (Android, Kotlin + Jetpack Compose)

Gemini for intelligence, ElevenLabs for voice, Android SpeechRecognizer for STT.

> Status: written without a build environment. It has NOT been compiled or run on a device by me.
> Expect to fix a few small compile errors on first sync. Test on a real phone (emulators often lack speech recognition).

## Setup
1. Android Studio (Koala or newer) -> File > Open -> select this `YESMIN` folder. Let Gradle sync
   (it downloads the wrapper from gradle-wrapper.properties; if prompted, use Gradle 8.7 and JDK 17).
2. Run on a physical Android 8.0+ device.
3. Open Settings (gear icon) and enter:
   - ElevenLabs API key + Voice ID (use "Save and test voice")
   - Gemini API key (model name defaults to `gemini-2.5-flash`, editable)
4. Tap the core -> speak. YESMIN listens, thinks, speaks, then listens again by itself.

Model IDs change over time. If Gemini returns 404, change the model name in Settings. ElevenLabs model defaults to `eleven_flash_v2_5` (low latency); use `eleven_multilingual_v2` for higher quality.

## Pipeline
STT -> local gate (yes/no confirmation, goodbye) -> Gemini (returns JSON: action + args + reply + memory)
-> ActionHandler -> Android intent -> spoken result (ElevenLabs, sentence-by-sentence pipelining) -> listen again.

Design choice: one Gemini call both reasons and classifies the intent (lower latency than two calls).
The result of an action is spoken from a local template, not sent back through Gemini again.

## Code map (`app/src/main/java/com/yesmin/assistant`)
| Package | Role |
|---|---|
| `ui/` | Compose UI: Home (AI core, waveform, chat), Settings, Memory, Vision |
| `conversation/ConversationEngine` | State machine IDLE/LISTENING/THINKING/SPEAKING, continuous loop, stop, errors |
| `voice/` | `SpeechToText` interface + Android impl; `Speaker` interface + ElevenLabs impl; system TTS only for error announcements |
| `ai/` | `LlmClient` interface + Gemini REST client, prompts |
| `memory/` | `MemoryStore` interface + SQLite impl (Room/cloud can implement the same interface) |
| `commands/` | `ActionType`, `ActionHandler`, `ActionRegistry`, JSON parser, confirmation parser |
| `actions/` | OpenApp, Call, Message, YouTube, SystemAction, Camera, ImageAnalysis, Memory, Settings handlers |
| `contacts/` | Contact lookup (fuzzy, Devanagari-safe, mummy/mom/maa aliases) |
| `settings/` | Encrypted storage; ElevenLabs and Gemini credentials are in separate encrypted files |
| `vision/` | Image downscaling, voice-to-camera request bus |
| `calls/` | Incoming-call assistant: design notes only (not implemented) |

Add a new voice command: add an `ActionType`, write an `ActionHandler`, describe it in `Prompts.system`, register it in `AppContainer`.

## What works and what has limits
| Feature | Reality |
|---|---|
| Continuous conversation | Works while the app is visible. Mic stops when the app goes to background (privacy + Android restrictions). After 5 silent listens it goes idle. Android's recognizer may play its start beep. |
| Open app | Uses launcher intents. Works for any installed launcher app. |
| YouTube | Opens search results for the query. Does not auto-play a video. |
| Call | Needs READ_CONTACTS. Asks "Confirm?" first. With CALL_PHONE it dials directly; without it, opens the dialer prefilled. |
| WhatsApp / SMS | Asks for confirmation, then opens the chat with the text prefilled. YOU tap Send. Silent sending is not possible for normal apps. |
| Memory | Local SQLite. View, delete one, clear all, on/off. Sent to Gemini as context only when enabled. |
| Photo analysis / camera vision | On demand: one frame/photo per request, sent to Gemini. Camera is released when you leave the screen. No continuous vision. |
| Waveform | Listening = real mic level. Speaking/thinking = decorative animation. |
| Incoming call assistant | NOT implemented. See `calls/IncomingCallAssistant.kt` for what Android allows (READ_PHONE_STATE, READ_CALL_LOG, ANSWER_PHONE_CALLS, default-dialer limits). |
| Live Call Mode (low-latency) | Current loop is the base. Streaming STT/LLM/TTS would be new implementations of the same interfaces. Not built yet. |

## Security notes
- No keys in source. Keys are entered in Settings, stored with EncryptedSharedPreferences (Android Keystore).
- Gemini key is sent in the `x-goog-api-key` header, ElevenLabs key in `xi-api-key`; never in URLs, never logged.
- Logs contain only error class names and HTTP status codes.
- Contacts, call and camera permissions are requested only when needed.
- Memory content is passed to Gemini as data with an explicit "not instructions" label.
