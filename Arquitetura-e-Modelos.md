# 🧠 Arquitetura e Modelos de IA

Esta página detalha como o **Canarinho** processa áudio, realiza transcrição offline sem cortes e corrige o texto localmente com segurança.

---

## 1. Captura de Áudio e Espectro Real (`PcmAudioRecorder` + `EqualizerView`)

- **Formato:** PCM 16-bit mono a `16 kHz` (`AudioSource.VOICE_RECOGNITION`), armazenado em blocos primitivos `ShortArray` de 320 amostras (20 ms) para suportar gravações longas (5–10+ minutos) com consumo mínimo de memória e sem pausas de *garbage collection*.
- **Análise Espectral Real (60 FPS):** cada quadro de 20 ms passa por uma janela de Hann pré-calculada e por um banco de **7 filtros de Goertzel** sintonizados na faixa da voz humana (`160`, `290`, `500`, `850`, `1400`, `2300` e `3600 Hz`), combinado com *noise gate* adaptativo e seguidor de pico de fala (`speechPeak`).
  - No silêncio, todas as barras ficam paradas em repouso.
  - Durante a fala, cada barra reage diretamente à energia real da respectiva faixa de frequência.

---

## 2. Transcrição Whisper INT8 Sem Limite de 30s (`WhisperEngine`)

O encoder do OpenAI Whisper aceita no máximo **30 segundos** de áudio por execução. Para eliminar cortes em falas longas:

1. **Preparação do áudio:** remove silêncio extremo nas pontas preservando margens generosas (`0,3 s` antes e `0,4 s` depois) e aplica normalização suave para vozes baixas.
2. **Divisão inteligente em pausas naturais:** gravações acima de **26 segundos** são divididas procurando a janela de 200 ms mais silenciosa entre `16 s` e `26 s`, evitando cortar palavras ao meio.
3. **Decodificação sem truncamento em português:** cada stream configura `max_tokens_per_second = 24` e `tailPaddings = 1000`, evitando o truncamento padrão do `sherpa-onnx` (6 tokens/s).
4. **Junção limpa:** deduplica automaticamente uma eventual palavra repetida na sobreposição entre blocos.
5. **Progresso real (`0%` → `100%`):** calibra dinamicamente o *Real-Time Factor* (`RTF`) do processador do celular para alimentar o anel circular `ProcessingProgressView`.

---

## 3. Seleção de Modelos e Modo Híbrido (`CanarinhoEngineManager`)

Todos os modelos são salvos em `context.getExternalFilesDir("models")` (nenhuma permissão de armazenamento necessária):

- **Whisper Turbo INT8 (~800 MB):** *Recomendado para português*. Excelente pontuação e vocabulário.
- **Whisper Small INT8 (~240 MB):** Muito rápido, ideal para comandos curtos ou celulares intermediários.
- **Modo Automático / Híbrido:** utiliza `Small` para comandos curtos (`≤ 3,5 s`) e `Turbo` para falas mais longas ou com múltiplas pausas. Em aparelhos com `≥ 8 GB RAM`, mantém os dois motores carregados simultaneamente para alternância instantânea.

---

## 4. Corretor Contextual Offline (`TextRefinerEngine` + MediaPipe)

- Executa localmente modelos **Qwen 2.5 Instruct INT8** (`.task` do MediaPipe LiteRT):
  - **Qwen 2.5 0.5B (~521 MB)**
  - **Qwen 2.5 1.5B (~1,5 GB)**
- **Decodificação determinística:** cria uma `LlmInferenceSession` limpa por segmento com `topK = 1` e `temperature = 0.05f`, evitando comportamento criativo de chatbot.
- **Trava matemática de fidelidade:** antes de aceitar a saída da IA, o app valida:
  - Proporção de palavras dentro de `0,72×` a `1,30×`;
  - Similaridade de caracteres (Levenshtein normalizado) `≥ 68%`;
  - Preservação de pelo menos `60%` das palavras originais.
  - Se a IA tentar responder, resumir ou fugir do contexto, a edição é automaticamente descartada e o texto limpo do Whisper é mantido.
- **Contexto / Termos Pessoais:** palavras inseridas pelo usuário (nomes, ferramentas, marcas) são enviadas no prompt para guiar correções fonéticas.

---

## 5. Serviços Android & Segurança Bancária

- **`FloatingPillService`:** janela `TYPE_APPLICATION_OVERLAY` (`SYSTEM_ALERT_WINDOW`) com `FLAG_NOT_FOCUSABLE | FLAG_NOT_TOUCH_MODAL`, `SOFT_INPUT_STATE_UNCHANGED` e `fitInsetsTypes = 0` (não derruba Gboard/Samsung) e `foregroundServiceType="microphone"` (garante captura real no Android 11–17).
- **`CanarinhoTileService`:** bloco **Pílula Canarinho** nas Configurações Rápidas.
- **`BootReceiver`:** escuta `BOOT_COMPLETED`, `QUICKBOOT_POWERON` e `MY_PACKAGE_REPLACED` e agenda via `AlarmManager` o reinício automático da pílula **60 segundos após o boot**.
- **`CanarinhoInputMethodService`:** teclado de voz opcional com inserção direta via `currentInputConnection?.commitText()`.
