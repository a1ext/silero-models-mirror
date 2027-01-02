# Silero models, a copy

Unmodified copies of two text-to-speech models by the [Silero Team](https://github.com/snakers4/silero-models),
kept for builds that need a faster download than the original server gives. This is not an
official Silero repository; get the models from the original project unless you have a reason not to.

The files are in the [releases](https://github.com/a1ext/silero-models-mirror/releases).

| File | Original | SHA-256 |
|---|---|---|
| `v5_6_ru.pt` (Russian) | https://models.silero.ai/models/tts/ru/v5_6_ru.pt | `04cc9b1d08ce38bcaa9d02c488d80d3e6806d17f7eaa7c95982f36a3cbf50b2e` |
| `v3_en.pt` (English) | https://models.silero.ai/models/tts/en/v3_en.pt | `02b71034d9f13bc4001195017bac9db1c6bb6115e03fea52983e8abcff13b665` |

## License

The models are the work of the Silero Team, under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) ([LICENSE](LICENSE), as
published with the original project): non-commercial use only, with attribution, and under the
same license.

## Other models kept here

The releases also hold unmodified copies of two models that are not Silero's and have their own
licenses. They are kept for the same reason: a build that does not depend on the original host.

| Release | Files | Original | License |
|---|---|---|---|
| [`whisper-small-1`](https://github.com/a1ext/silero-models-mirror/releases/tag/whisper-small-1) | `model.bin`, `config.json`, `tokenizer.json`, `vocabulary.txt` | [Systran/faster-whisper-small](https://huggingface.co/Systran/faster-whisper-small) at commit `536b0662742c02347bc0e980a01041f333bce120` (OpenAI's `whisper-small`, converted by Systran) | MIT |
| [`e5-small-1`](https://github.com/a1ext/silero-models-mirror/releases/tag/e5-small-1) | `model.onnx`, `tokenizer.json` | `onnx/` of [intfloat/multilingual-e5-small](https://huggingface.co/intfloat/multilingual-e5-small) at commit `614241f622f53c4eeff9890bdc4f31cfecc418b3` | MIT |

The SHA-256 of each file is in its release's notes. The CC BY-NC-SA license above is of the
Silero models only.
