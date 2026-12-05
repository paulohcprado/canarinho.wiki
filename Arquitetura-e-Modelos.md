# 🧠 Arquitetura, Modelos de IA & ML Adaptativo / Architecture, AI Models & Adaptive ML

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

### 1. Pipeline de Voz 100% Local (`org.canarinho.voice`)
1. **Captura em RAM (`PcmAudioRecorder`):** grava áudio PCM 16 kHz em blocos primitivos (`ShortArray`) sem nunca escrever arquivos de áudio em disco; analisa 7 bandas da voz humana via **Goertzel + janela de Hann** a 60 FPS para o espectro visual.
2. **Pré-processamento & Compressão de Silêncio (`WhisperEngine`):** remove silêncios nas pontas, normaliza ganho suave e **comprime pausas mortas (`> 1,0 s`) para `0,35 s`**, acelerando a decodificação sem cortar sílabas.
3. **Chunking Inteligente de Falas Longas:** gravações acima de 26 segundos são divididas automaticamente nas pausas naturais (entre 16 s e 26 s) com deduplicação na junção, superando o teto de 30 s do Whisper para ditados de 1 min, 5 min+.
4. **Decodificação Whisper INT8 (`Sherpa-ONNX`):**
   - **Whisper Turbo INT8 (~800 MB):** máxima precisão e pontuação.
   - **Whisper Small INT8 (~240 MB):** mais leve e rápido para comandos curtos ou dispositivos com menos RAM.
   - **Modo Híbrido (`Auto`):** usa Small para comandos curtos (`≤ 3,5 s`) e Turbo para frases longas/complexas.
5. **⚡ Aceleração por Aprendizado Adaptativo Local (`v0.12-alpha` • `org.canarinho.voice.ml`):**
   - **Fast-Path de Correções Aprendidas (`< 2 ms`):** consulta o banco SQLite privado (`canarinho_adaptive_ml.db`) para aplicar correções exatas, substituições fonéticas frequentes e classificar falas limpas com vocabulário conhecido — evitando acionar o LLM local Qwen 2.5 quando seguro (**economia típica de 1,5 s a 5 s**).
   - **Multi-Armed Bandit (UCB1) para Threads CPU:** testa e fixa automaticamente o número de threads CPU mais rápido na topologia ARM *big.LITTLE* do seu aparelho com base no RTF real observado.
   - **Controle de Tamanho + Priorização LFU com Decaimento Temporal:** prioridade dada por $P = \text{hits} \cdot (0{,}25 + 0{,}75\,e^{-\lambda \Delta t}) + 0{,}5\cdot\text{conf}$; quando o banco se aproxima do limite escolhido pelo usuário (**2 MB a 50 MB**), poda automaticamente entradas raras/antigas e executa `VACUUM`, mantendo sempre o que você mais usa.
   - **Exportação e Importação Criptografada (`.canarinhodb`):** **AES-256-GCM + PBKDF2-HMAC-SHA256 (100.000 iterações)** via SAF (**zero permissão de armazenamento**).
6. **Corretor Contextual Offline (`TextRefinerEngine` + MediaPipe LiteRT):**
   - **Qwen 2.5 0.5B (~521 MB)** ou **1.5B (~1,5 GB)** em sessão determinística (`topK = 1`, `temperature = 0.05`) com prompts multilíngues (`pt`, `en`, `es`, `auto`) e **trava matemática de fidelidade** (similaridade Levenshtein + preservação de palavras).
7. **🔊 Leitor de Tela 100% Offline (Opcional • `v0.13-alpha` • `org.canarinho.voice.reader`) — Zero Acessibilidade:**
   - **Opt-in na aba Modelos (`switch_screen_reader`):** desativado por padrão; o gesto de segurar/arrastar a pílula até o **`✕`** embaixo para fechar funciona sempre.
   - **Captura em RAM sempre atualizada (`MediaProjection` + `ImageReader` em `HandlerThread` + `TransientFrameBuffer`):** 1 única aprovação por sessão (no Android 14+ com `MediaProjectionConfig.createConfigForDefaultDisplay()`), drenagem contínua de frames antigos, respeito automático a `FLAG_SECURE` de apps bancários e encerramento imediato ao fechar `✕`.
   - **Seleção de Área (`RegionSelectActivity` + `CropSelectionView`):** recorte retangular ou Tela Inteira na primeira captura; frame apagado da RAM imediatamente após o OCR.
   - **OCR Embarcado + Reflow + Fatiamento (`ScreenOcrEngine` + `ScreenTextMerger`):** ML Kit Latin 100% offline, reflow natural de parágrafos/hifenizações (`reflowOcrParagraphs`) e fatiamento automático de *scrolling screenshots*.
   - **Mini-Player com `🔄 Auto`, `+ Próx. tela` e `🗣️ Voz` (`OfflineTtsReader`):** seleção automática de voz offline natural (`com.google.android.tts` + botão **`🗣️ Voz`**), **`+ Próx. tela`** direto sem reabrir recorte, **`🔄 Auto: ON`** (detecta fim da rolagem e enfileira novos trechos automaticamente em RAM), além de `PROCESS_TEXT` e `ACTION_SEND` (`text/plain` e `image/*`).

### 2. Suíte de Testes Unitários e Integrados (31 testes no CI)
| Suíte | Tipo | O que valida |
|---|---|---|
| `AdaptiveCryptoTest` | Unitário (7) | Round-trip AES-256-GCM/PBKDF2, salt/IV únicos, rejeição de senha errada, adulteração GCM e cabeçalho inválido |
| `AdaptiveScoringTest` | Unitário (4) | Prioridade LFU + decaimento temporal, seleção de threads UCB1 Bandit, regras de fast-path e extração fonética |
| `TextRefinerEngineTest` | Unitário (4) | Trava matemática de fidelidade, rejeição de alucinações, limpeza leve e prompts PT/EN/ES/AUTO |
| `WhisperAudioPipelineTest` | Unitário (4) | Chunking > 26 s abaixo do teto de 30 s, compressão de pausas longas e deduplicação na junção |
| `ScreenTextMergerTest` | Unitário (8) | Deduplicação exata/fuzzy após rolagem, cabeçalhos fixos, prints longos, reflow de parágrafos, fatiamento TTS e detecção visual de rolagem |
| `AdaptiveLearningIntegrationTest` | Integrado (4) | SQLite real via Robolectric: aprendizado até fast-path, poda LFU sob limite de tamanho, toggle liga/desliga e backup/restore criptografado |

---

## 🇺🇸 English

### 1. 100% On-Device Speech Pipeline (`org.canarinho.voice`)
1. **RAM-Only Audio Capture (`PcmAudioRecorder`):** records 16 kHz PCM into primitive `ShortArray` buffers with zero disk audio files and drives a 60 FPS 7-band Goertzel human-voice spectrum.
2. **Preprocessing & Long-Pause Compression (`WhisperEngine`):** trims edge silence, applies gentle normalization, and compresses dead mid-utterance pauses (`> 1.0s`) down to `0.35s`.
3. **Unlimited-Length Smart Chunking:** splits recordings > 26 s at quiet natural pauses with boundary word deduplication.
4. **Whisper INT8 Decoding (`Sherpa-ONNX`):** Turbo (~800 MB), Small (~240 MB), or Hybrid Auto mode.
5. **⚡ On-Device Adaptive ML Acceleration (`v0.12-alpha` • `org.canarinho.voice.ml`):**
   - **Learned Fast-Path (`< 2 ms`):** queries local SQLite (`canarinho_adaptive_ml.db`) for exact corrections, recurring phonetic substitutions, and familiar clean speech — skipping the heavy Qwen 2.5 LLM pass (**1.5s–5s saved**).
   - **UCB1 Multi-Armed Bandit CPU Thread Optimizer:** discovers the fastest CPU thread count for your phone's ARM *big.LITTLE* topology from measured RTF.
   - **Bounded Storage + LFU Time-Decay Pruning:** configurable cap (**2 MB – 50 MB**), ON/OFF toggle, automatic lowest-priority pruning + `VACUUM`.
   - **Password-Encrypted Backup (`.canarinhodb`):** **AES-256-GCM + PBKDF2-HMAC-SHA256 (100,000 iterations)** via SAF (zero storage permissions).
6. **Optional On-Device Contextual Refiner (`TextRefinerEngine` + MediaPipe LiteRT):** deterministic Qwen 2.5 0.5B/1.5B (`topK = 1`, `temperature = 0.05`) with multilingual prompts (`pt`, `en`, `es`, `auto`) and a mathematical Levenshtein faithfulness guard.
7. **🔊 100% Offline Screen Reader (Optional • `v0.13-alpha` • `org.canarinho.voice.reader`):** opt-in toggle in Models (OFF by default), one-approval RAM-only `MediaProjection` session with continuous `ImageReader` draining (respects `FLAG_SECURE`), interactive crop or Full Screen, bundled offline ML Kit OCR with paragraph reflow (`reflowOcrParagraphs`) and tall scrolling-screenshot slicing, high-quality offline voice selection (`com.google.android.tts` + 1-tap `🗣️ Voice`), direct `+ Next screen`, `🔄 Auto: ON` scroll-follow mode, plus `PROCESS_TEXT` and `ACTION_SEND`.

### 2. Automated Unit & Integration Test Suite (31 tests in CI)
Executed automatically via `./gradlew :app:testDebugUnitTest` on every push and Pull Request:
- `AdaptiveCryptoTest` (7), `AdaptiveScoringTest` (4), `TextRefinerEngineTest` (4), `WhisperAudioPipelineTest` (4), `ScreenTextMergerTest` (8), and `AdaptiveLearningIntegrationTest` (4 Robolectric + real SQLite integration tests).
