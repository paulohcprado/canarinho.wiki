# 📲 Guia de Instalação e Uso / Installation & Usage Guide

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

### Requisitos
- Android **8.0 (API 26) ou superior**, arquitetura **`arm64-v8a`**.
- Espaço livre: ~250 MB (Whisper Small), ~850 MB (Whisper Turbo) e opcionalmente ~550 MB a 1,6 GB para o Corretor Contextual Qwen 2.5.

### Passo a passo de instalação
1. Baixe **`Canarinho-v0.13-alpha-arm64.apk`** em **[Releases](https://github.com/paulohcprado/canarinho/releases)** (verifique opcionalmente o **SHA-256** publicado na página da Release) e instale no aparelho.
2. **Escolha seu idioma no 1º uso:** ao abrir o app pela primeira vez, selecione **🇧🇷 Português (Brasil)**, **🇺🇸 English** ou **🇪🇸 Español**. Você pode trocar de idioma a qualquer momento pelo botão **`🌐 PT / EN / ES`** no topo da tela inicial ou na aba **Modelos**.
3. Vá até a aba **Modelos** e conceda apenas:
   - **Microfone** (`RECORD_AUDIO`)
   - **Sobreposição** (`SYSTEM_ALERT_WINDOW`)
   - *Nenhuma permissão de Acessibilidade ou Armazenamento é solicitada.*
4. Baixe o **Whisper Turbo INT8** (recomendado) — e, se desejar, baixe o **Qwen 2.5** e preencha seus termos pessoais:
   - **Proteção de Dados Móveis:** caso você esteja nos dados móveis ou rede tarifada, o Canarinho avisa o tamanho do download, sugere **Aguardar Wi-Fi** (iniciando automaticamente quando um Wi-Fi ilimitado conectar) e exige **2 confirmações explícitas** antes de baixar sem Wi-Fi.
5. Na aba **Início**, ative **Botão Flutuante (Sob Demanda)** (ou adicione o bloco **Pílula Canarinho** nas Configurações Rápidas).

### Uso diário
- **Gravar e parar:** toque na pílula (o espectro reage à sua voz) e toque novamente para encerrar; acompanhe o anel de `0%` a `100%`.
- **Copiar ou Enviar:** o texto é copiado automaticamente para a área de transferência, salvo em **Última Transcrição** e exibido em um chip flutuante com **Copiar** e **Enviar**.
- **Ler a tela em voz alta (100% offline e opcional):** ative **Leitor de Tela Offline** na aba **Modelos**; depois segure a pílula parada (~0,7 s), selecione a área desejada (ou toque em **Tela Inteira**) e use o mini-player flutuante (*Play/Pausar*, velocidade `1.0x–2.0x`, **`🗣️ Voz`**, **`🔄 Auto: ON`** para ler automaticamente ao rolar a página e **`+ Próx. tela`** direto). Também funciona selecionando texto → **Ouvir no Canarinho** ou compartilhando textos e prints longos com rolagem.
- **Ocultar rapidamente:** segure ou arraste a pílula até o alvo circular **`✕`** na base da tela, toque na notificação ou use o bloco nas Configurações Rápidas.
- **Após reiniciar o celular:** com a opção ligada na aba **Início**, a pílula reaparece 1 minuto após o aparelho ligar.

### Compilando do código-fonte
Pré-requisitos: JDK 17+, Android SDK (`compileSdk 35`, `minSdk 26`), Gradle 8.7+.
```bash
git clone https://github.com/paulohcprado/canarinho.git
cd canarinho
gradle :app:assembleDebug :app:lintDebug :app:assembleRelease
```

---

## 🇺🇸 English

### Requirements
- Android **8.0 (API 26) or higher**, **`arm64-v8a`** architecture.
- Free storage: ~250 MB (Whisper Small), ~850 MB (Whisper Turbo), and optionally ~550 MB–1.6 GB for the Qwen 2.5 contextual refiner.

### Installation Steps
1. Download **`Canarinho-v0.13-alpha-arm64.apk`** from **[Releases](https://github.com/paulohcprado/canarinho/releases)** (you can verify the **SHA-256** checksum published in the release notes) and install it.
2. **Choose your language on first launch:** pick **🇧🇷 Português (Brasil)**, **🇺🇸 English**, or **🇪🇸 Español**. You can switch languages anytime via the **`🌐 PT / EN / ES`** button at the top of the Home screen or in the **Models** tab.
3. Go to the **Models** tab and grant only:
   - **Microphone** (`RECORD_AUDIO`)
   - **Display over other apps** (`SYSTEM_ALERT_WINDOW`)
   - *No Accessibility or Storage permissions are ever requested.*
4. Download **Whisper Turbo INT8** (recommended) — and optionally **Qwen 2.5** with your personal vocabulary context:
   - **Mobile Data Guard:** if you are on cellular or a metered connection, Canarinho displays the approximate size, recommends **Wait for Wi-Fi** (auto-starting once unmetered Wi-Fi connects), and requires **2 explicit confirmations** before downloading over mobile data.
5. On the **Home** tab, enable **Floating Pill Button** (or add the **Canarinho Pill** Quick Settings tile).

### Daily Usage
- **Record & stop:** tap the pill (real voice spectrum animates) and tap again to transcribe (`0%` → `100%` progress ring).
- **Copy or Send:** automatically copies to clipboard, updates **Last Transcription**, and shows a quick floating chip with **Copy** and **Send**.
- **Read screen aloud (100% offline & optional):** enable **Offline Screen Reader** in the **Models** tab; then hold the pill still (~0.7s), select the desired region (or tap **Full Screen**), and use the floating mini-player (*Play/Pause*, speed `1.0x–2.0x`, **`🗣️ Voice`**, **`🔄 Auto: ON`** to read automatically as you scroll down, and direct **`+ Next screen`**). Also available via **Read with Canarinho** (`PROCESS_TEXT`) and **Share** (text or native scrolling screenshots).
- **Quick hide:** hold or drag the pill onto the bottom `✕` target, tap its notification, or toggle via Quick Settings.
- **After reboot:** when enabled on the Home tab, automatically restores 1 minute after device startup.

### Building from Source
Prerequisites: JDK 17+, Android SDK (`compileSdk 35`, `minSdk 26`), Gradle 8.7+.
```bash
git clone https://github.com/paulohcprado/canarinho.git
cd canarinho
gradle :app:assembleDebug :app:lintDebug :app:assembleRelease
```
