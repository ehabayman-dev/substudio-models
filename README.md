# SubStudio PRO model files

These are the model files the SubStudio PRO app downloads when you first use a tool that needs one (background removal, smart brush, enhance, voice isolation, auto captions, voice). They are mirrored here from their original places, and the app checks each file's SHA-256 before using it.

Release `models-v1` holds every file. Download link pattern:
https://github.com/ehabayman0808-cell/substudio-models/releases/download/models-v1/FILE

Files (the app's own names):
- rvm-mobilenetv3.onnx (person background removal, GPL-3.0, from PeterL1n/RobustVideoMatting)
- isnet-general-use.onnx (object background removal, from danielgatis/rembg)
- slimsam-77-encoder.onnx, slimsam-77-decoder.onnx (smart brush, from Xenova/slimsam-77-uniform)
- realesr-general-x4v3.onnx (enhance, from CoderViking/realesr-general-x4v3-onnx)
- gtcrn_simple.onnx (voice isolation, from k2-fsa/sherpa-onnx)
- ggml-tiny.en.bin, ggml-tiny.bin, ggml-base.en.bin, ggml-base.bin, ggml-small.en.bin, ggml-small.bin (auto captions, from ggerganov/whisper.cpp)
- kokoro-int8-multi-lang-v1_0.tar.bz2, kokoro-multi-lang-v1_0.tar.bz2, sherpa-onnx-pocket-tts-int8-2026-01-26.tar.bz2 (voices, from k2-fsa/sherpa-onnx)

Files are copied unchanged. No code lives in this repository.
