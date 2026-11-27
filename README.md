# Directorr models

Speech-to-text models Directorr's footage tools download when Hugging Face can't be reached
(for example on Claude's own cloud computer, whose network only allows some sites).

They are unchanged copies of the CTranslate2 conversions of OpenAI Whisper:

| Files (release `whisper-v1`) | Original |
| --- | --- |
| `small.en-*` | [Systran/faster-whisper-small.en](https://huggingface.co/Systran/faster-whisper-small.en) |
| `small-*` | [Systran/faster-whisper-small](https://huggingface.co/Systran/faster-whisper-small) |

`SHA256SUMS` lists each file's checksum. Licence: MIT (OpenAI Whisper; Systran's conversion), see LICENSE.
