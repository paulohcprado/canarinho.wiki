# 📲 Guia de Instalação e Uso / Installation & Usage Guide

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

### Requisitos
- Android **8.0 (API 26) ou superior**, arquitetura **`arm64-v8a`**.
- Espaço livre: ~250 MB (Whisper Small), ~850 MB (Whisper Turbo) e opcionalmente ~550 MB a 1,6 GB para o Corretor Contextual Qwen 2.5.

### Passo a passo de instalação
1. Baixe **`Canarinho-v0.11-alpha-arm64.apk`** em **[Releases](https://github.com/paulohcprado/canarinho/releases)** e instale no aparelho.
2. Abra o **Canarinho**, vá até a aba **Modelos** e conceda apenas:
   - **Microfone** (`RECORD_AUDIO`)
   - **Sobreposição** (`SYSTEM_ALERT_WINDOW`)
   - *Nenhuma permissão de Acessibilidade ou Armazenamento é solicitada.*
3. Baixe o **Whisper Turbo INT8** (recomendado para português) — e, se desejar, baixe o **Qwen 2.5** e preencha seus termos pessoais.
4. Na aba **Início**, ative **Botão Flutuante (Sob Demanda)** (ou adicione o bloco **Pílula Canarinho** nas Configurações Rápidas).

### Uso diário
- **Gravar e parar:** toque na pílula (o espectro reage à sua voz) e toque novamente para encerrar; acompanhe o anel de `0%` a `100%`.
- **Copiar ou Enviar:** o texto é copiado automaticamente para a área de transferência, salvo em **Última Transcrição** e exibido em um chip flutuante com **Copiar** e **Enviar**.
- **Ocultar rapidamente:** segure a pílula parada por ~1 segundo ou use o bloco nas Configurações Rápidas.
- **Após reiniciar o celular:** com a opção ligada na aba **Início**, a pílula reaparece 1 minuto após o aparelho ligar.

### Compilando do código-fonte
Pré-requisitos: JDK 17+, Android SDK (`compileSdk 35`, `minSdk 26`), Gradle 8.7+.
```bash
git clone https://github.com/paulohcprado/canarinho.git
cd canarinho
./gradlew assembleRelease
adb install -r app/build/outputs/apk/release/app-release.apk
```

---

## 🇺🇸 English

### Requirements
- Android **8.0 (API 26) or higher**, **`arm64-v8a`** architecture.
- Free storage: ~250 MB (Whisper Small), ~850 MB (Whisper Turbo), and optionally ~550 MB–1.6 GB for the Qwen 2.5 contextual refiner.

### Installation Steps
1. Download **`Canarinho-v0.11-alpha-arm64.apk`** from **[Releases](https://github.com/paulohcprado/canarinho/releases)** and install on your device.
2. Open **Canarinho**, go to the **Modelos** tab, and grant only:
   - **Microphone** (`RECORD_AUDIO`)
   - **Display over other apps** (`SYSTEM_ALERT_WINDOW`)
   - *No Accessibility or Storage permissions are ever requested.*
3. Download **Whisper Turbo INT8** (recommended) — and optionally **Qwen 2.5** with your custom vocabulary context.
4. On the **Início** tab, toggle **Botão Flutuante** (or add the **Pílula Canarinho** Quick Settings tile).

### Daily Usage
- **Record & stop:** tap the pill (real voice spectrum animates) and tap again to transcribe (`0%` → `100%` progress ring).
- **Copy or Send:** automatically copies to clipboard, updates **Última Transcrição**, and shows a quick floating chip with **Copy** and **Send**.
- **Quick hide:** long-press the pill (~1 s) or toggle via Quick Settings.
- **After reboot:** when enabled on the Home tab, automatically restores 1 minute after device startup.

### Building from Source
Prerequisites: JDK 17+, Android SDK (`compileSdk 35`, `minSdk 26`), Gradle 8.7+.
```bash
git clone https://github.com/paulohcprado/canarinho.git
cd canarinho
./gradlew assembleRelease
adb install -r app/build/outputs/apk/release/app-release.apk
```
