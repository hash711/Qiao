# Bridge

**Live bilingual captions for macOS and Windows**

Read what someone is saying alongside its translation. Bridge processes speech on your computer. Choose a meeting app, a browser, system audio or a microphone, then search, copy or manually export your captions to Word.

[**Download Free 0.7.1**](https://github.com/hash711/Qiao/releases/tag/v0.7.1)  ·  [Release history](https://github.com/hash711/Qiao/releases)  ·  [SHA-256 checksums](https://github.com/hash711/Qiao/releases/download/v0.7.1/SHA256SUMS.txt)

| Download | Requirements | Open after extracting the entire ZIP |
| --- | --- | --- |
| [**Mac · Apple silicon**](https://github.com/hash711/Qiao/releases/download/v0.7.1/Bridge-Free-0.7.1-macOS-arm64.zip) | macOS 27 or later | **Bridge.app** |
| [**Windows · x64**](https://github.com/hash711/Qiao/releases/download/v0.7.1/Bridge-Free-0.7.1-win-x64.zip) | Windows 11, AVX2, FMA, F16C and Microsoft Edge WebView2 Runtime | **Bridge.exe** |

Each ZIP is about 1.67 GB and includes the local speech and translation models. GitHub’s automatic **Source code** downloads contain repository documentation only.

> **Preview build.** The Mac app has an ad hoc signature and has not been notarized by Apple. The Windows app is unsigned and has not been tested on a Windows PC. If your system blocks launch, keep its security protections enabled.

## First session

1. Click the globe to select your interface language. Choose the spoken language on the left and the translation on the right. Try **Text demo** first. It uses sample sentences and no audio.
2. Get permission to transcribe. Select the narrowest audio source that covers your meeting. A browser can include other tabs, and system audio can include notifications. The microphone is optional and has a separate switch.
3. Start captions and check the confirmation screen. Choose the longer phrasing option if pauses split a sentence. Verify names, numbers and dates against the original speech.
4. Export to Word before clearing the session if you need a copy. The free edition has no automatic Word archive, history, knowledge library or suggested answers.

## One name in each language

| Interface | App name | Quick start |
| --- | --- | --- |
| English | Bridge | Select the globe, choose a language pair and try Text demo. |
| 简体中文 | 桥 | 先点地球图标选界面语言，再选发言和译文语言，点「文字演示」试译。 |
| 日本語 | 橋 | 地球アイコンで表示言語を選び、「テキストデモ」でお試しください。 |
| Français | Pont | Cliquez sur le globe, choisissez les deux langues et essayez la démonstration sans micro. |
| Español | Puente | Pulsa el globo, elige los dos idiomas y prueba la demostración sin micrófono. |
| Русский | Мост | Нажмите на значок глобуса, выберите два языка и запустите текстовую демонстрацию. |
| Deutsch | Brücke | Über das Globussymbol die Sprache wählen, das Sprachpaar auswählen und die Textdemo starten. |

The seven languages above work in either direction. Changing the translation pair leaves the app name unchanged. With **Use system language**, some other devices show a localized name, such as **جسر** in Arabic, with English controls.

## 中文使用说明

请按上表选择系统，下载免费版 ZIP 后完整解压。Mac 打开 Bridge.app，Windows 打开 Bridge.exe。Mac 版为本地临时签名，尚未公证。Windows 版未签名，尚未在 Windows 实机验证。若系统拦截，请保留安全设置。

网页会议请选择实际参会的浏览器，暂停其他标签页的音频。只想听电脑的播放声音时，选择「系统音频」并保持麦克风关闭。请在获得许可后开始转写。应用在本机处理声音，不保存录音。免费版可搜索、复制和手动导出双语字幕，需要留存时请在清空本场前导出 Word。

## Models and permissions

Speech recognition uses [Whisper](https://github.com/openai/whisper) with [whisper.cpp](https://github.com/ggml-org/whisper.cpp), or supported on-device Apple speech resources on Mac. Translation uses [Hy-MT2-1.8B](https://huggingface.co/tencent/Hy-MT2-1.8B-GGUF) and [llama.cpp](https://github.com/ggml-org/llama.cpp). The Mac version can also use installed Apple translation resources. Third-party notices and licenses are included in **Resources/Licenses** inside each app distribution.

© 2026–2027 hash711. You may use the free edition at no charge and share the [official download page](https://github.com/hash711/Qiao/releases). Re-uploading, redistributing or reselling the app requires the author's permission. All other rights in the original work are reserved to the extent applicable. Third-party licenses remain in effect.

免费版可免费使用，欢迎分享官方链接。未经作者许可，请勿另行上传、分发或转售本应用。第三方组件仍适用各自的许可。
