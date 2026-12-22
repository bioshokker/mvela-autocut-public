<p align="center"><img src="Mvela.svg" width="84" alt="Mvela"></p>
<h1 align="center">Mvela Autocut</h1>
<p align="center">Editing tools for Adobe Premiere Pro 2027 on Windows</p>
<p align="center"><b>Beta 0.12.7</b> · English / Italiano · <a href="GUIDA.md">Guida in italiano</a></p>

**[Download the Windows beta](https://github.com/bioshokker/mvela-autocut-public/releases/tag/v0.12.7-beta)** · Free for personal and professional testing. No Mvela subscription. Adobe Premiere Pro is required separately. External AI services may charge fees. Follow **Releases** for builds and use **Issues** to suggest a feature or report a problem.

## From the first cut to the final caption

| Tool | What to try |
| --- | --- |
| Silence removal | Choose a dialogue track, mark In and Out, then preview the pauses before cutting. |
| Subtitles | Transcribe speech locally with Whisper. Compare AI suggestions with the original wording, listen again and edit a single line. |
| Auto Zoom | Review suggested zooms and choose the destination video track. |
| AI editing | Explore speech highlights and scene suggestions. Review the proposed edit before applying it. |

## Test a build

1. Open **Releases**, read its notes and look for the Windows installer under **Assets**. The source archives on this page contain documentation only.
2. Close Premiere Pro, run the installer and choose the components you need. Local AI models require additional disk space.
3. Open a copy of a test project. Go to **Window → Extensions → Mvela Autocut**.
4. Follow the [five-minute test](TESTING.md). Check audio sync and transitions before saving. Direct edits may require several undo operations.

**Target environment** · Windows x64, Premiere Pro 27.x and CEP 12. AI results vary by model and recording. Local processing is available. If you select an external provider, content may be sent to that provider.

## Feedback

Open **Issues → New issue** and choose a bug report or feature request. English and Italian are welcome. Public reports are visible to everyone. Remove names, private paths, footage and API keys before posting.

[Beta notes](CHANGELOG.md) · [Test guide](TESTING.md) · [Guida italiana](GUIDA.md)

This repository contains public documentation and feedback resources. The plugin source is maintained privately. Mvela is an independent project and is not affiliated with Adobe.
