# OpenWorker for Intel Macs (unofficial port)

Andrew Ng's OpenWorker officially ships for Apple Silicon Macs. This is an **unofficial community port** to Intel (x86_64) Macs. The full app runs, voice input and all.

> ⚠️ **Not built, reviewed, endorsed, or supported by the OpenWorker team.** Report issues with this build here, not to the official project.

Ported by **Zakariya Syed**:
[YouTube](https://youtube.com/@noblehacksacademy) ·
[LinkedIn](https://www.linkedin.com/in/zakariya-syed/) ·
[X](https://x.com/ZakariyaHacks) ·
[GitHub](https://github.com/noblehacks)

MIT licensed (see LICENSE, unchanged from the original). Not affiliated with the OpenWorker project.

## Download and install

1. Grab `OpenWorker_0.1.6_x86_64.dmg` from [Releases](../../releases)
2. Drag OpenWorker into Applications
3. On first launch, right click the app, then choose Open (it is unsigned, simply because there is no $99 Apple certificate)

**Needs:** an Intel Mac running macOS 12 or newer (this build was tested on macOS 13.7), plus an API key (Claude, OpenAI, Gemini) or local [Ollama](https://ollama.com) models (free, no key).

**Verify your download:** the SHA-256 fingerprint of the DMG is published in the release. Check yours with `shasum -a 256 OpenWorker_0.1.6_x86_64.dmg` and compare.

## What was changed

Exactly two edits vs upstream commit `4766e59` from July 23, 2026:

1. `surfaces/gui/src-tauri/src/lib.rs`: enable Voice Input on Intel Macs (the speech engine already supports CPU)
2. `surfaces/gui/src-tauri/tauri.conf.json`: auto update turned off (official updates target Apple Silicon and would not apply to this build)

Voice input works, tested on a real Intel Mac. Transcription takes a few seconds on older machines.

<details>
<summary>Full diff</summary>

```diff
diff --git a/surfaces/gui/src-tauri/src/lib.rs b/surfaces/gui/src-tauri/src/lib.rs
--- a/surfaces/gui/src-tauri/src/lib.rs
+++ b/surfaces/gui/src-tauri/src/lib.rs
@@ -321,16 +321,16 @@ fn voice_input_compatibility() -> (bool, String, Option<String>) {
         .and_then(|part| part.parse::<u32>().ok())
         .unwrap_or(0);
     let apple_silicon = std::env::consts::ARCH == "aarch64";
-    let supported = apple_silicon && major >= 12;
+    // Intel port: whisper runs on the CPU path on both architectures; macOS 12+
+    // is the only requirement.
+    let supported = major >= 12;
     let architecture = if apple_silicon {
         "Apple Silicon"
     } else {
         "Intel"
     };
     let summary = format!("macOS {version} · {architecture}");
-    let reason = if !apple_silicon {
-        Some("Voice Input currently requires an Apple Silicon Mac (M1 or newer).".to_owned())
-    } else if major < 12 {
+    let reason = if major < 12 {
         Some("Voice Input requires macOS 12 or newer.".to_owned())
     } else {
         None
diff --git a/surfaces/gui/src-tauri/tauri.conf.json b/surfaces/gui/src-tauri/tauri.conf.json
--- a/surfaces/gui/src-tauri/tauri.conf.json
+++ b/surfaces/gui/src-tauri/tauri.conf.json
@@ -45,10 +45,7 @@
   },
   "plugins": {
     "updater": {
-      "endpoints": [
-        "https://download.openworker.com/latest.json",
-        "https://github.com/andrewyng/openworker/releases/latest/download/latest.json"
-      ],
+      "endpoints": [],
       "pubkey": "dW50cnVzdGVkIGNvbW1lbnQ6IG1pbmlzaWduIHB1YmxpYyBrZXk6IDVCNzEzRjY5OTkzNUNBNjkKUldScHlqV1phVDl4VzBvTnFLLytzaDkzNVd3WWNuUm8yNE95WTBFNnBtcGF1RENxeTRuNVhQeloK",
       "windows": {
         "installMode": "passive"
```

</details>

## Build it yourself

Don't trust random binaries? Build your own identical DMG on any Intel Mac in about 35 minutes. Install Rust (rustup), Node 18 or newer, and [uv](https://docs.astral.sh/uv/) first, then from the repo root:

```bash
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -e '.[dev]' pyinstaller typer tzdata
cd surfaces/gui && npm ci && cd ../..
bash packaging/build_dmg.sh
```

The DMG appears in `surfaces/gui/src-tauri/target/release/bundle/dmg/`.

## License

MIT, copyright (c) 2024 Andrew Ng, unchanged (see [LICENSE](LICENSE)). Port details in [MODIFICATIONS.md](MODIFICATIONS.md). The original project lives at [github.com/andrewyng/openworker](https://github.com/andrewyng/openworker).
