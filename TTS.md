# Brave on-device TTS test page

`tts.html` tests Brave's on-device voices through the Web Speech API
(`speechSynthesis`). The voices are PocketTTS (Kyutai) that runs on the
device, with two runtimes:

- **LiteRT** (native code in a utility process): the voices
  `Brave <Voice> (<Language>)`, 7 languages.
- **ONNX Runtime Web** (Wasm in a hidden worker page): the voices
  `Brave <Voice> (English, ONNX)`.

Page: `https://yrliou.github.io/speech-test-page/tts.html`

## Before you start

- Use a Brave build of the brave-core branch `tts-onnx` (both runtimes) or
  `tts-litert` (LiteRT only). These are prototypes: there is no download and
  no setting. The model folders come from command-line flags.
- Start the build with a new profile and the model folders:

  ```
  "<src>/out/Component_arm64/Brave Browser Development.app/Contents/MacOS/Brave Browser Development" \
    --use-mock-keychain --user-data-dir=/tmp/tts-test-profile \
    --brave-tts-model-dir=<LiteRT folder: pocket-tts-brave-litert> \
    --brave-tts-onnx-dir=<ONNX export folder: brave-brain TTS/PocketTTS> \
    https://yrliou.github.io/speech-test-page/tts.html
  ```

  Use only one of the two model flags to get only one runtime.

## Test steps

1. The line next to the voice list shows "… voices, N Brave in M
   languages". With both flags, N is 162: 161 LiteRT voices and 1 ONNX
   voice.
2. Choose **Brave Alba (English)** (LiteRT) and press **Speak**. The text
   below the buttons marks each word while it is spoken. The log shows
   `start`, one `boundary` line for each word, `end`, and
   `speak to start N ms`.
3. Choose **Brave Alba (English, ONNX)**. It is at the end of the list.
   Press **Speak** with the same text, and compare.
4. Press **Pause**, **Resume** and **Cancel** while it speaks. The log shows
   `pause`, `resume` and `error interrupted`.

Notes:

- A page can speak only after a click. If the log shows
  `error not-allowed`, press **Speak** again.
- The first ONNX utterance after the browser starts takes about 2 s: the
  worker page starts and loads the model. After 60 s without speech, the
  worker stops and frees its memory (`--brave-tts-idle-seconds`).
- Choose another voice to get the sample text of its language.

## Automated runs

Start the browser with `--autoplay-policy=no-user-gesture-required`, then
open the page with `?auto=1&scenario=<name>&voice=<voice name prefix>`, for
example:

```
https://yrliou.github.io/speech-test-page/tts.html?auto=1&scenario=basic&voice=Brave%20Alba%20(English,%20ONNX)
```

| Scenario | What it does |
|---|---|
| `basic` | Speaks the text once |
| `pause` | Pauses after 2.5 s for 1.5 s |
| `cancel` | Cancels after 2 s |
| `queue` | Speaks two short sentences in a row |
| `repeat` | Speaks the text 3 times, and logs speak to start for each |
| `languages` | Speaks a sample with the first Brave voice of each language |

The log stays on the page. The last line is `done: <scenario>`.
