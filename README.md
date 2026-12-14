# estudio-ferramentas

Cópias das ferramentas que a extensão do estúdio de edição baixa na primeira abertura, para não depender de site de
terceiro continuar no ar. Cada Release é uma etiqueta fixa: os arquivos não mudam depois de publicados.

**Quem confere é a extensão.** A lista do que baixar (arquivo, endereço e sha256) vai dentro da extensão; arquivo com
sha256 diferente é descartado. O `pecas-<plataforma>.json` de cada Release repete essa lista, para conferência.

Este repositório só guarda ferramentas de terceiros, como vieram (ou montadas por script a partir de origem fixa). O
código do estúdio não mora aqui.

## Peças e licenças

| Peça | Origem | Licença |
|---|---|---|
| ffmpeg e ffprobe 8.0 | build estática de [zackees/ffmpeg_bins](https://github.com/zackees/ffmpeg_bins), zip com sha256 fixo | GPL. Código-fonte: [ffmpeg.org](https://ffmpeg.org/download.html) |
| Node 24.21.0 | [nodejs.org](https://nodejs.org/dist/v24.21.0/), tarball oficial com sha256 fixo | MIT ([nodejs/node](https://github.com/nodejs/node)) |
| node_modules (HyperFrames e puppeteer) | `npm ci` de um `package-lock.json` fixo (sha512 de cada pacote) | a de cada pacote (MIT e outras), dentro de cada pasta |
| Chromium (snapshot 1669021, o ponto do Chrome 152.0.7977.42 do puppeteer 25.8.0) | [chromium-browser-snapshots](https://storage.googleapis.com/chromium-browser-snapshots/index.html) | BSD-3-Clause e outras ([LICENSE](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/LICENSE)) |
| RVM (rvm_mobilenetv3_fp32.onnx) | [PeterL1n/RobustVideoMatting v1.0.0](https://github.com/PeterL1n/RobustVideoMatting/releases/tag/v1.0.0) | GPL-3.0 |
| Whisper large-v3 turbo (MLX) | [mlx-community/whisper-large-v3-turbo](https://huggingface.co/mlx-community/whisper-large-v3-turbo), revisão fixa | MIT (Whisper da OpenAI) |
| ECAPA (identificação de voz) | [speechbrain/spkrec-ecapa-voxceleb](https://huggingface.co/speechbrain/spkrec-ecapa-voxceleb) | Apache-2.0 |
| Python da voz (CPython 3.13.16 com torch e speechbrain) | [python-build-standalone](https://github.com/astral-sh/python-build-standalone) pelo `uv`, bibliotecas com hash | PSF, BSD (torch), Apache-2.0 (speechbrain) e outras |
