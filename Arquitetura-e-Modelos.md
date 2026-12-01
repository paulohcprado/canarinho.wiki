# 🧠 Arquitetura e Modelos de IA / Architecture & AI Models

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

### 1. Captura de Áudio e Espectro Real (`PcmAudioRecorder` + `EqualizerView`)
- PCM 16-bit mono a `16 kHz` (`AudioSource.VOICE_RECOGNITION`) em blocos primitivos `ShortArray` de 320 amostras (20 ms) — baixo uso de RAM mesmo em gravações longas (5–10+ min).
- Janela de Hann pré-calculada + banco de **7 filtros de Goertzel** na faixa da voz humana (`160`, `290`, `500`, `850`, `1400`, `2300` e `3600 Hz`) com *noise gate* adaptativo e seguidor de pico: calmo no silêncio, reativo 1:1 à voz.

### 2. Transcrição Whisper INT8 Sem Limite de 30 s (`WhisperEngine`)
- Margens generosas de silêncio (`0,3 s` antes / `0,4 s` depois) e normalização suave de vozes baixas.
- **Divisão inteligente em pausas naturais:** gravações acima de **26 s** buscam a janela de 200 ms mais silenciosa entre `16 s` e `26 s`, evitando cortar palavras e contornando o limite de 30 s do Whisper.
- `max_tokens_per_second = 24` e `tailPaddings = 1000` evitam truncamento em português.
- Calibração dinâmica do *Real-Time Factor* (`RTF`) alimenta o anel circular `ProcessingProgressView` (`0%` → `100%`).

### 3. Modelos & Modo Híbrido (`CanarinhoEngineManager`)
Salvos em `context.getExternalFilesDir("models")` (zero permissão de armazenamento):
- **Whisper Turbo INT8 (~800 MB):** recomendado para português.
- **Whisper Small INT8 (~240 MB):** mais leve e rápido para comandos curtos.
- **Modo Automático / Híbrido:** usa `Small` para comandos curtos (`≤ 3,5 s`) e `Turbo` para falas mais longas ou complexas.

### 4. Corretor Contextual Offline (`TextRefinerEngine` + MediaPipe)
- Modelos **Qwen 2.5 Instruct INT8** (`0.5B` ~521 MB ou `1.5B` ~1,5 GB) com `LlmInferenceSession` determinístico (`topK = 1`, `temperature = 0.05`).
- **Trava matemática de fidelidade:** exige proporção de palavras entre `0,72×` e `1,30×`, similaridade Levenshtein `≥ 68%` e preservação `≥ 60%` das palavras originais — impedindo alucinações ou fuga do contexto.
- Campo **Contexto / Termos Pessoais** para guiar correções fonéticas do seu vocabulário.

### 5. Serviços Android & Segurança
- **`FloatingPillService`:** `TYPE_APPLICATION_OVERLAY` (`SYSTEM_ALERT_WINDOW`) com `FLAG_NOT_FOCUSABLE | FLAG_NOT_TOUCH_MODAL`, `SOFT_INPUT_STATE_UNCHANGED`, `fitInsetsTypes = 0` e `foregroundServiceType="microphone"` — sem Acessibilidade e compatível com bancos, carteiras cripto e apps corporativos.
- **`CanarinhoTileService`:** bloco **Pílula Canarinho** nas Configurações Rápidas.
- **`BootReceiver`:** agenda via `AlarmManager` o reinício automático da pílula **60 s após o boot**.
- **`CanarinhoInputMethodService`:** teclado de voz opcional com `commitText()`.

---

## 🇺🇸 English

### 1. Audio Capture & Real Spectrum (`PcmAudioRecorder` + `EqualizerView`)
- 16 kHz mono 16-bit PCM stored in primitive 320-sample (20 ms) `ShortArray` chunks for low memory footprint on 5–10+ minute recordings.
- Precomputed Hann window + **7-band Goertzel filter bank** across human voice frequencies (`160`–`3600 Hz`) with adaptive noise gate and peak follower: stationary in silence, 1:1 reactive to real speech.

### 2. Unlimited-Length Whisper INT8 Transcription (`WhisperEngine`)
- Generous leading/trailing padding (`0.3 s` / `0.4 s`) and gentle normalization for quiet voices.
- **Pause-aware chunking:** recordings longer than **26 s** split at the quietest 200 ms pause between `16 s` and `26 s`, bypassing Whisper's 30 s encoder ceiling with clean boundary deduplication.
- `max_tokens_per_second = 24` and `tailPaddings = 1000` prevent token-limit truncation.
- Live RTF calibration drives the circular `ProcessingProgressView` (`0%` → `100%`).

### 3. Models & Hybrid Routing (`CanarinhoEngineManager`)
Stored in app-scoped `context.getExternalFilesDir("models")` (zero storage permissions):
- **Whisper Turbo INT8 (~800 MB):** highest accuracy and punctuation.
- **Whisper Small INT8 (~240 MB):** ultra-fast for short commands.
- **Auto / Hybrid Mode:** routes quick commands (`≤ 3.5 s`) to `Small` and longer/complex utterances to `Turbo`.

### 4. On-Device Contextual AI Refiner (`TextRefinerEngine` + MediaPipe)
- Optional **Qwen 2.5 Instruct INT8** (`0.5B` ~521 MB or `1.5B` ~1.5 GB) running in fresh deterministic `LlmInferenceSession` (`topK = 1`, `temperature = 0.05`).
- **Mathematical faithfulness guard:** enforces word-count ratio (`0.72×`–`1.30×`), Levenshtein similarity `≥ 68%`, and `≥ 60%` original word preservation so the model can never hallucinate or drift off-context.
- **Personal Vocabulary / Context** field for domain-specific phonetic corrections.

### 5. Android Services & Security
- **`FloatingPillService`:** `TYPE_APPLICATION_OVERLAY` (`SYSTEM_ALERT_WINDOW`) with `FLAG_NOT_FOCUSABLE | FLAG_NOT_TOUCH_MODAL`, `SOFT_INPUT_STATE_UNCHANGED`, `fitInsetsTypes = 0`, and `foregroundServiceType="microphone"` — zero Accessibility, safe alongside banking, crypto, enterprise, and personal apps.
- **`CanarinhoTileService`:** **Pílula Canarinho** Quick Settings tile.
- **`BootReceiver`:** schedules automatic pill startup **60 s after device boot** via `AlarmManager`.
- **`CanarinhoInputMethodService`:** optional Voice Keyboard IME using `commitText()`.
