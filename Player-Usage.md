## What gets read aloud
By default the mod speaks text from these sources:
- **Chat** — messages typed in chat. Lines starting with `/` (commands) are ignored.
- **System** — system messages such as join/leave, death messages, and other server notices.
- **Achievement** — advancement and achievement popups.
- **Status** — status and toast notifications.

Other mods can register their own sources through the API and have their text spoken too. Speech is generated locally on your computer; nothing is uploaded.

## First run: download the voice model
The voice model is not bundled in the jar (it would make the download enormous). It is fetched once, the first time the mod needs to speak.

1. Launch the game with the mod installed and join any world or server.
2. Run `/speakerapi test Hello, this is a test`.
3. The game prints `模型缺失, 已开始后台下载 (~334MB, 仅首次)` and downloads the model (about 334 MB, once). Progress is shown in the game log.
4. When it finishes, run the command again — the text is now spoken aloud.

The model is stored under your game's `config/speakerapi/` folder and is reused on every later launch, so you only download it once.

Tip: run `/speakerapi status` at any time to check whether the engine is ready and which model is loaded.

## Trying it out
- `/speakerapi test <text>` — speak the given text. If the model isn't loaded yet, this also starts the download.
- `/speakerapi stop` — stop everything currently speaking.

## Choosing a voice
List the built-in voices with `/speakerapi voices`. Each voice has an id such as `zh_female_natural` or `zh_male_natural`. Voices are Chinese-first and can read mixed Chinese/English text.

## Making speech come from a place (positional audio)
Speech can be tied to a position in the world, so it sounds like it comes from that direction and gets quieter with distance:

```
/speakerapi sayat <x> <y> <z> <text>
```

For example, `/speakerapi sayat 100 64 200 Welcome to the village` plays the line as if it were coming from the block at those coordinates. If the listener position isn't available, playback falls back to centered (still audible).

## Routing speech to a sound category
You can bind output to a Minecraft sound slider so you can mix it with the rest of your audio:

```
/speakerapi category <name>
```

Valid names: `master`, `music`, `records`, `weather`, `block`, `hostile`, `neutral`, `player`, `ambient`, `voice`.

## Replacing the system narrator (optional)
Speaker API can take over the system text-to-speech (Windows Narrator / SAPI), so other mods and the game itself speak through this mod instead:

```
/speakerapi systemtts on
/speakerapi systemtts off
```

## Managing models
- `/speakerapi status` — engine and model status (default model, loaded state, voices, active speech).
- `/speakerapi model <id>` — switch to a model and load it (downloads it first if missing).
- `/speakerapi download <id>` — download a model without switching to it.

The default, currently built-in model id is `kokoro-multilang`.

## Command reference
| Command | What it does |
| --- | --- |
| `/speakerapi` | Show usage. |
| `/speakerapi test <text>` | Speak the text (starts the model download if needed). |
| `/speakerapi stop` | Stop all speech. |
| `/speakerapi voices` | List available voices. |
| `/speakerapi status` | Show engine and model status in chat. |
| `/speakerapi sayat <x> <y> <z> <text>` | Speak as if from a world position. |
| `/speakerapi category <name>` | Bind output to a sound category. |
| `/speakerapi systemtts <on\|off>` | Replace the system narrator. |
| `/speakerapi model <id>` | Select and load a model. |
| `/speakerapi download <id>` | Download a model only. |

## Troubleshooting
- **Nothing is spoken, and chat says the model is loading.** The first download is about 334 MB; wait for it to finish (watch the log) and try again.
- **`未知模型` (unknown model).** The id you typed isn't in the registry; run `/speakerapi status` to see the available ids.
- **Speech is centered instead of positional.** Positional audio needs a valid client listener position — be in a world, with the game not paused.
- **You installed it on a server.** The mod is client-side only; remove it from the server and install it on your client.

## Supported versions
- Minecraft 1.19.2 — Forge (Java 17)
- Minecraft 1.20.1 — Forge (Java 17)
- Minecraft 1.21.1 — NeoForge (Java 21)
