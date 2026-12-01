# 🔒 Privacy by Design

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

> **“Nenhuma aplicação de alto desempenho deveria estar acima da segurança. Essa é nossa cultura e nossa vanguarda.”**

### O que é *Privacy by Design*?
**Privacy by Design** (*“privacidade desde a concepção”*) é a prática de incorporar a proteção de dados pessoais e a privacidade desde o início de qualquer projeto, sistema, produto ou processo, em vez de adicioná-las apenas depois de prontos. Criado na década de 1990 por **Ann Cavoukian**, é a base de normas como a **LGPD** (Brasil) e o **GDPR** (Europa).

### Os 7 Princípios Fundamentais no Canarinho

1. **Proativo e não reativo:** removemos `AccessibilityService` (`BIND_ACCESSIBILITY_SERVICE`) e permissões de armazenamento amplo (`MANAGE_EXTERNAL_STORAGE`, `READ_EXTERNAL_STORAGE`), garantindo segurança e compatibilidade total com bancos, aplicativos financeiros, carteiras de criptomoedas, sistemas de segurança, ferramentas corporativas de trabalho (e-mail e colaboração) e qualquer app particular.
2. **Privacidade como padrão (*Privacy by Default*):** sem conta, sem login e sem telemetria — 100% offline desde o primeiro uso.
3. **Privacidade incorporada ao design:** motores de IA locais (**Sherpa-ONNX + Whisper INT8** e **MediaPipe + Qwen 2.5**) integrados ao núcleo, com modelos isolados em `context.getExternalFilesDir("models")`.
4. **Funcionalidade total (soma positiva):** ditado de alta precisão, falas longas sem corte (1 min, 5 min+), espectro real a 60 FPS e revisão contextual local sem abrir mão da segurança.
5. **Segurança de ponta a ponta:** áudio PCM mantido apenas em memória volátil (`ShortArray` em RAM) durante a gravação e descartado logo após transcrever.
6. **Visibilidade e transparência:** código aberto sob **Licença MIT**, indicadores visuais claros de escuta (espectro real) e processamento (`0%` → `100%`).
7. **Respeito pela privacidade do usuário:** controle total sobre microfone, botão flutuante (ocultável em 1 s ou via Configurações Rápidas), modelos, início no boot e IA contextual.

---

## 🇺🇸 English

> **“No high-performance application should ever come above security. That is our culture and our vanguard.”**

### What is *Privacy by Design*?
**Privacy by Design** embeds personal data protection and privacy into systems and products from inception rather than adding them later. Created in the 1990s by **Ann Cavoukian**, it forms the foundation of modern privacy regulations such as **LGPD** (Brazil) and **GDPR** (Europe).

### The 7 Foundational Principles in Canarinho

1. **Proactive not reactive:** `AccessibilityService` (`BIND_ACCESSIBILITY_SERVICE`) and broad storage permissions (`MANAGE_EXTERNAL_STORAGE`, `READ_EXTERNAL_STORAGE`) are completely removed, ensuring seamless safety alongside banking apps, financial/crypto wallets, security apps, corporate email & collaboration suites, and personal apps.
2. **Privacy as the default (*Privacy by Default*):** no accounts, no logins, no telemetry — 100% offline from first launch.
3. **Privacy embedded into design:** on-device AI engines (**Sherpa-ONNX + Whisper INT8** and **MediaPipe + Qwen 2.5**) are built into the core with models isolated in `context.getExternalFilesDir("models")`.
4. **Full functionality (positive-sum):** accurate dictation, unlimited-length recording (1 min, 5 min+), real 60 FPS voice spectrum, and local contextual refinement without compromising security.
5. **End-to-end security:** PCM audio exists strictly in volatile RAM (`ShortArray`) during capture and is discarded immediately after transcription.
6. **Visibility and transparency:** 100% open-source under the **MIT License**, with clear visual feedback for active listening and processing (`0%` → `100%`).
7. **Respect for user privacy:** complete user control over microphone, floating pill (1 s long-press or Quick Settings to hide), models, post-reboot auto-start, and contextual AI.
