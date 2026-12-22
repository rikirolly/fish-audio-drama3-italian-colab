# Fish Audio Drama 3 — Italian TTS (Google Colab)

Progetto pronto per **Google Colab** per testare la sintesi vocale (**Text-to-Speech**) in **italiano** con **Fish Audio Drama 3** (`drama-3`), il modello espressivo di Fish Audio con indicazioni di regia in linguaggio naturale, tag inline (`<whisper>`, `<emphasis>`, ecc.), dialoghi multi-speaker e voice cloning.

## Apri subito in Google Colab

| Notebook | Modalità | Runtime Colab richiesto | Link |
| :--- | :--- | :--- | :--- |
| **1. Italian TTS via API (`drama-3`)** | API ufficiale Fish Audio (`POST /v1/tts`, header `model: drama-3`) | **Colab Gratuito (CPU)** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rikirolly/fish-audio-drama3-italian-colab/blob/main/notebooks/01_fish_audio_drama3_italian_api.ipynb) |
| **2. Local GPU Self-Hosted (Bonus)** | Pesi open-weights `fishaudio/drama-3-int4` / `fishaudio/drama-3` via SGLang-Omni | **Colab Pro (A100 / H100)** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rikirolly/fish-audio-drama3-italian-colab/blob/main/notebooks/02_fish_audio_drama3_local_gpu_sglang.ipynb) |

## Contenuto del notebook principale (`01_fish_audio_drama3_italian_api.ipynb`)

1. **Setup sicuro della API key** tramite **Colab Secrets** (`FISH_API_KEY`) con fallback interattivo.
2. **Confronto neutro vs espressivo** con indicazioni di regia in italiano (`[trattenendo a stento le lacrime]`, `[respiro tremante]`, `[piccola risata amara]`) e tag su parole specifiche (`<whisper>`, `<emphasis>`).
3. **Cambio di emozione nella stessa battuta** (esempi thriller e commedia).
4. **Dialogo multi-speaker in italiano** (`<|speaker:0|>`, `<|speaker:1|>`, `<|speaker:2|>`) generato in un'unica richiesta.
5. **Testo misto italiano/inglese** e pronuncia di numeri, date e codici.
6. **Voice Cloning zero-shot** opzionale caricando una clip audio `.wav`/`.mp3` via MessagePack.
7. **Esportazione** in ZIP o salvataggio su Google Drive.

## Come usarlo su Google Colab

1. Clicca sul badge **Open in Colab** qui sopra (oppure apri [colab.research.google.com](https://colab.research.google.com/) → **GitHub** → inserisci `rikirolly/fish-audio-drama3-italian-colab`).
2. Per il notebook API, crea una chiave su [fish.audio/app/api-keys](https://fish.audio/app/api-keys/).
3. In Colab, apri il pannello **Secrets** (icona chiave nella barra laterale sinistra), aggiungi `FISH_API_KEY` e attiva l'accesso al notebook.
4. Esegui le celle in ordine (`Runtime → Esegui tutto`).
5. Per salvare le tue modifiche su GitHub direttamente da Colab: **File → Salva una copia in GitHub**.

## Nota sui pesi open-weights

Il modello open-weights `fishaudio/drama-3` è un MoE da **35B parametri (3B attivi)**:
- Checkpoint FP8 (`fishaudio/drama-3`): **37,0 GB** di pesi → richiede A100 80GB o H100.
- Checkpoint INT4 (`fishaudio/drama-3-int4`): **20,8 GB** di pesi (GPTQ-Marlin, Compute Capability ≥ 8.0) → richiede A100/H100 (non compatibile con T4 15 GB di Colab gratuito).

Per l'uso su Colab gratuito il notebook consigliato è quindi **`01_fish_audio_drama3_italian_api.ipynb`**.
