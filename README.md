# Notlok

Notlok transcribes meetings, lectures and voice memos on macOS and Windows. It mixes your microphone and system audio into one transcript so you can follow both sides of a call. Copy the text or ask a local or hosted model for a summary.

[Download v2.0.6](https://github.com/ssilistre/Notlok/releases/tag/v2.0.6) · [Build 3.0 from source](#build-from-source) · [Türkçe](README.tr.md)

**Which version should I use?** The free edition of v2.0.6 limits recordings to one minute. History and AI reports require Premium. The [unreleased 3.0 rewrite](CHANGELOG.md) removes those limits. Build from source to use the features shown below.

| System | v2.0.6 installer |
| --- | --- |
| macOS 13 or later on Apple silicon | [Disk image (.dmg)](https://github.com/ssilistre/Notlok/releases/download/v2.0.6/Notlok_2.0.6_aarch64.dmg) |
| Windows 10 or 11 on x64 | [Setup (.exe)](https://github.com/ssilistre/Notlok/releases/download/v2.0.6/Notlok_2.0.6_x64-setup.exe) or [Installer (.msi)](https://github.com/ssilistre/Notlok/releases/download/v2.0.6/Notlok_2.0.6_x64_en-US.msi) |

<details>
<summary>macOS download and the “damaged app” warning</summary>

The macOS app is not notarized by Apple. If macOS reports that Notlok is damaged, check the download source before proceeding. The following one-time workaround removes all extended attributes, including quarantine, from the app in Applications. Only use it if you trust the copy you installed.

```sh
xattr -cr /Applications/Notlok.app
```

</details>

## Your first recording in 3.0

<p>
  <img src="docs/record-en.jpg" width="49%" alt="The Record tab shows the live transcript of a release planning meeting" />
  <img src="docs/history-en.jpg" width="49%" alt="History shows the transcript alongside a summary, decisions and two action items" />
</p>

1. **Download a speech model.** The first screen suggests **Large v3 Turbo (compact)**, a 574 MB download. Once the model loads, the record button becomes available. [Whisper](https://github.com/ggerganov/whisper.cpp) can then transcribe offline without an account or an AI server.
2. **Choose what to capture.** Allow microphone access and select your microphone in **Settings**. Leave **Record system audio too** on for a call, or turn it off for a voice memo. On macOS, system audio needs Screen Recording permission. Reopen Notlok after granting it.
3. **Start recording.** Try saying “We agreed to simplify the recording screen. The test plan is due Friday.” Text appears about every 20 seconds. Press **Stop recording** to transcribe the final part, even if you only spoke for a few seconds.
4. **Copy the text** or open it again in **History**. Notlok saves each new section of text as it appears. Audio stays in memory, so there is no audio file to replay.

In **Settings** you can set the spoken language to English, Turkish or automatic detection. The interface is available in English and Turkish with light, dark and system themes.

<details>
<summary>Compare the seven Whisper downloads</summary>

| Model | Download |
| --- | --- |
| Tiny | 77 MB |
| Base | 147 MB |
| Small | 487 MB |
| Large v3 Turbo (compact, quantized) | 574 MB |
| Medium | 1.5 GB |
| Large v3 Turbo | 1.6 GB |
| Large v3 | 3.1 GB |

For a smaller first download, select **Other models** and choose **Tiny**. Notlok downloads the models you choose from [ggerganov/whisper.cpp on Hugging Face](https://huggingface.co/ggerganov/whisper.cpp) into the `models` directory in its app data folder.

</details>

## Turn a transcript into a report

Reports are optional. The speech model handles transcription. A second model reads the transcript when you ask for a report.

1. Pick a server in **Settings** and save an API key if required. For a local server, start it with a model loaded.
2. Select a model or type its ID if the list is empty. Changing the server address clears the model selection.
3. Choose **Action items** to extract the Friday deadline from the sample memo. Try **Meeting summary** to include decisions or **Lecture notes** for a class. You can edit the instruction.
4. Open a transcript and select **Create report**. Check the result against the original text before sharing it.

| Server | Base URL | API key |
| --- | --- | --- |
| Ollama | `http://localhost:11434/v1` | Optional |
| LM Studio | `http://localhost:1234/v1` | Optional |
| OpenRouter | `https://openrouter.ai/api/v1` | Required |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` | Required |

You can also enter a custom base URL for a server that supports the OpenAI Chat Completions API. Remote addresses require HTTPS. Plain HTTP works only with `localhost` or a loopback address.

## Where your data goes

- **Recordings.** Audio is processed in memory. Transcripts and reports live in `history.json` in the app data folder. In **History**, you can delete one entry or choose **Delete all**.
- **Reports.** When you select **Create report**, Notlok sends the transcript and instruction to the selected server. To keep the text on your computer, use a model running on it.
- **API keys.** Notlok stores keys in macOS Keychain or Windows Credential Manager. On first launch, 3.0 imports existing 2.x history and keys.
- **Other connections.** Notlok downloads speech models from Hugging Face, asks the configured server for its model list and checks GitHub for updates.

## Build from source

Install Node.js 22 and stable Rust. On macOS you also need the Xcode Command Line Tools. On Windows install the MSVC build tools, CMake and LLVM. Run these commands from the repository root.

```sh
npm ci
npm run tauri dev
```

To build the installer, run `npm run tauri build`.

<details>
<summary>Development, checks and releases</summary>

The [React interface](src/) has [Vitest tests](tests/). The [Rust core](src-tauri/core/) and [its tests](src-tauri/core/tests/) cover audio mixing, history, model selection and report requests without audio hardware. The [Tauri app](src-tauri/src/) captures system audio through the [Swift bridge](src-tauri/swift/) on macOS and WASAPI loopback on Windows.

Run `make olc` for formatting, Clippy, TypeScript and Biome. Before opening a pull request, run the full checks, including Rust and frontend tests and a frontend build.

```sh
make qa                # Docker
make qa RUST= NODE=    # Local Rust and Node.js
```

[GitHub Actions](.github/workflows/build.yml) builds the desktop app on macOS and Windows for pull requests. Maintainers use [prepare-release.sh](prepare-release.sh) to update versions, commit and tag. Pushing a version tag builds installers for a draft release. [notarize.sh](notarize.sh) requires an Apple developer account to notarize a disk image.

</details>

Issues and pull requests are welcome. Notlok's source code is available under the [MIT License](LICENSE).
