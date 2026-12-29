<p align="center"><img src="docs/images/icon.png" width="96" alt="Reveal Studio Upscaling PRO icon"></p>

# Reveal Studio Upscaling PRO

AI video upscaling and enhancement for Windows. Version 1.0.

Reveal Studio runs SeedVR, VOSR and Kandinsky models on your own NVIDIA graphics card. Your videos never leave your computer. The official version is free to use, with every model included, no time limit and no serial key.

![Main window with the before and after slider](docs/images/main-window.png)

## Features

- Upscale videos and images by 2, 3 or 4 times, or restore them at their original size
- Render a single frame with the chosen model before you start a long job
- Compare the source and the result with a slider or side by side
- Process several files in a queue, and save the queue to use it again
- Export H.265, H.264, ProRes 422 HQ or a PNG sequence, with the original audio
- Denoise, deinterlace, sharpen and add film grain
- Adapt automatically to the available video memory
- Resume interrupted model downloads and verify them with checksums

![Side by side comparison](docs/images/comparison.png)

## Models

| Model | Versions | Processing | Suggested video memory |
| --- | --- | --- | --- |
| SeedVR 1.4B | FP16 | Groups of frames | 6 GB |
| SeedVR 2 | 3B, 7B, 7B Sharp (FP16) | Groups of frames | 12 to 24 GB |
| SeedVR 2.5 | 3B FP8, Q8, Q4; 7B and 7B Sharp FP8, Q4 | Groups of frames | 6 to 16 GB |
| VOSR 2.0 | 1.4B | Frame by frame | 12 GB |
| Kandinsky ImageSR 2.0 | 4B | Frame by frame | 16 GB |

The SeedVR 2.5 entries are SeedVR 2 weights in reduced-memory formats for the community 2.5 engine. VOSR and Kandinsky are image models, so fine texture can flicker in moving footage. Use a SeedVR model for the most stable video.

![List of available models](docs/images/models.png)

## Built with

![Languages: JavaScript 66.1%, CSS 13.8%, Python 13.0%, HTML 7.0%](docs/images/languages.svg)

| Language | Used for |
| --- | --- |
| JavaScript | Desktop application, job queue and downloads (Electron and Node.js) |
| Python | AI engine that runs the models (PyTorch with CUDA) |
| HTML and CSS | User interface |

The figures cover the code written for this software, without the third-party engines. The source code is not public, so GitHub does not show its own language statistics for this repository.

## Requirements

- Windows 10 or 11, 64-bit
- NVIDIA graphics card, RTX 20 series or newer, with a recent driver
- 32 GB of system memory recommended for 4K and 8K output
- About 8 GB of free disk space for the AI engine, plus 2 to 17 GB per model
- [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe)

## Installation

1. Download `Reveal_Studio_Upscaling_PRO_1.0_Portable.rar` from the Releases page.
2. Extract the whole archive to a folder you can write to, such as `C:\RevealStudio`.
3. Run `Reveal Studio Upscaling PRO.exe`.
4. Open a video and click **Start Upscaling**. The software installs the AI engine (about 3 GB) and downloads the selected model the first time.

![A job in progress](docs/images/queue-running.png)

## Limits of version 1.0

- HDR sources are converted to SDR without tone mapping.
- MP4 output stops at 8192 pixels. Use ProRes or a PNG sequence up to 16K.
- Subtitles and chapters are not copied.
- AMD and Intel graphics cards are not supported.

## Credits

- [SeedVR2](https://github.com/ByteDance-Seed/SeedVR) by ByteDance Seed
- [SeedVR2 engine 2.5](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler) by numz and AInVFX
- [SeedVR2-1.4B](https://huggingface.co/lvladikov/SeedVR2-1.4B) by lvladikov
- [VOSR](https://github.com/cswry/VOSR) by its authors, with the frame engine of [vsVOSR2](https://github.com/Selur/vsVOSR2)
- [Kandinsky ImageSR 2.0](https://github.com/kandinskylab/kandinsky-image-sr) by Kandinsky Lab
- [FFmpeg](https://ffmpeg.org)

The model weights are downloaded from their authors' repositories. Full notices are in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

The screenshots use demo artwork and sample hardware values. The "After" image is the original artwork, not the output of a model.

## License

Copyright (c) 2026 Aaron Stanley. All rights reserved.

This is proprietary software, not open source. You may use the official, unmodified version free of charge once you accept the license, which the software shows at the first start.

Without written permission from Aaron Stanley, you may not:

- fork this repository or publish a derived version
- modify the software or reuse its code, interface, name or logo
- redistribute, mirror, sell or rent the software

To ask for permission, open an issue in this repository. See [LICENSE](LICENSE) for the full terms. Third-party components keep their own licenses.

## Verify your copy

The program is digitally signed by Aaron Stanley and checks its own files at every start. A changed copy does not open. The certificate is self-signed, so Windows does not list the publisher as verified. To check it, open the properties of the program, choose **Digital Signatures**, and compare the SHA-256 fingerprint of the certificate:

```
B4:F3:6D:D6:83:01:D2:F3:35:6A:86:2B:44:BC:BC:11:1E:8F:28:87:21:60:41:27:62:98:5A:B2:EF:90:BB:AC
```

Download the software only from the Releases page of this repository.
