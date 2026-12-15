# EcoKure Themis-G

Themis-G is a small AI model that runs on your own PC, inside the EcoKure Terminal and the EcoKure app. It reads everyday wording, such as "what's 15% of 240", and suggests which EcoKure lane should handle it: maths, units, safety, rules or none. EcoKure checks that suggestion against the question's own wording, and only EcoKure's lanes produce an answer. Nothing the model writes is shown as an answer.

**Most people should not download the model from here.** Install it with the Themis-G setup from [ecokure.com/get-the-app](https://ecokure.com/get-the-app#themis). The setup shows these terms, lets you choose a folder, downloads the model and checks its fingerprint.

## Files in each release

| File | What it is |
|---|---|
| `themis-g-router-1.1-Q4_K_M.gguf` | the model: 4-bit (Q4_K_M), for llama.cpp, 806,057,952 bytes |
| `THEMIS-TERMS.txt` | terms of use (EcoKure terms and the Gemma Terms of Use) |
| `NOTICE.txt` | the Gemma notice and the notices of the included runtime |

SHA-256 of the model:

```
83b8ba7a6906c148e953023952f845d38099019494455f28ebaa8e11a17216d9
```

Check it on Windows with `Get-FileHash .\themis-g-router-1.1-Q4_K_M.gguf`.

## Air-gapped PCs

Download the setup and the model file on a PC with internet access, copy both across, run the setup and choose "Use a file I have". For IT teams:

```
EcoKure-Themis-Setup.exe /S /ACCEPT-TERMS /MODEL=themis-g-router-1.1-Q4_K_M.gguf
```

## Gemma

Themis-G is a modified version of Google's Gemma 3 1B (instruction-tuned), fine-tuned by EcoKure to write one-line routes and then quantised to 4-bit. Gemma is provided under and subject to the Gemma Terms of Use found at [ai.google.dev/gemma/terms](https://ai.google.dev/gemma/terms). Use is subject to the [Gemma Prohibited Use Policy](https://ai.google.dev/gemma/prohibited_use_policy). If you pass Themis-G on, pass these terms on with it.

## Limits

Themis-G can choose the wrong lane. When EcoKure's checks refuse its choice, nothing is answered. It is not a source of facts or advice, and it is not for emergencies: always call your local emergency number.

Questions: admin@ecokure.com
