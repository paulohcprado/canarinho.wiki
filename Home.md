# 🐤 Bem-vindo à Wiki do Canarinho

O **Canarinho** (`com.pcestari.flowlocal`) é um aplicativo Android de ditado por voz **100% offline e privado**, projetado para transcrever falas curtas ou longas diretamente no processador do celular — sem enviar áudio para a nuvem, sem precisar de `AccessibilityService` e sem bloquear aplicativos bancários (como o Nubank).

---

## 🎯 Por que o Canarinho existe?

A maioria dos aplicativos de ditado por voz no Android apresenta um de dois problemas:
1. **Privacidade:** enviam todo o áudio falado para servidores externos na nuvem.
2. **Bloqueios em apps bancários:** aplicativos com botão flutuante que usam `AccessibilityService` (`BIND_ACCESSIBILITY_SERVICE`) são frequentemente bloqueados por sistemas antifraude de bancos brasileiros (Nubank, Itaú, Bradesco, etc.) quando instalados fora da Play Store.

O **Canarinho v0.11-alpha** resolve ambos os problemas:
- **Processamento 100% local:** reconhecimento de fala via **OpenAI Whisper (INT8)** no motor nativo **Sherpa-ONNX** (`arm64-v8a`) e revisão contextual opcional via **Qwen 2.5** no **MediaPipe LiteRT**.
- **Zero Acessibilidade e Zero Armazenamento Amplo:** utiliza apenas `RECORD_AUDIO`, `SYSTEM_ALERT_WINDOW` (sobreposição sob demanda), `FOREGROUND_SERVICE_MICROPHONE` e `RECEIVE_BOOT_COMPLETED`.
- **Assinatura própria de Release (`v2`/`v3`):** sem depender da Play Store.

---

## 🚀 Principais Recursos (`v0.11-alpha`)

| Recurso | Descrição |
|---|---|
| **Botão Flutuante Sob Demanda** | Liga/desliga no app, pelo bloco **Pílula Canarinho** nas Configurações Rápidas ou segurando a pílula por ~1 s. |
| **Início Automático após Reinício** | Reativa a pílula automaticamente com **atraso de 1 minuto (60 s)** após o aparelho reiniciar. |
| **Fluxo Copiar + Enviar** | Copia a transcrição para a área de transferência, salva no card **Última Transcrição** e mostra um chip flutuante com botões **Copiar** e **Enviar**. |
| **Falas Longas Sem Corte** | Divide automaticamente áudios acima de 26 s em pausas naturais de silêncio (superando o limite de 30 s do Whisper). |
| **Espectro Real a 60 FPS** | Analisador Goertzel de 7 bandas da voz humana (160 Hz – 3600 Hz) com *noise gate* adaptativo. |
| **Progresso em Porcentagem (`0%` → `100%`)** | Anel circular dourado exibindo em tempo real o avanço do processamento. |
| **Corretor Contextual Offline (IA Local)** | Qwen 2.5 (0.5B / 1.5B) determinístico com **trava matemática de fidelidade** e dicionário de termos pessoais. |
| **Modo Híbrido (`Small` + `Turbo`)** | Alterna automaticamente entre **Small** (comandos ≤ 3.5 s) e **Turbo** (frases longas/complexas). |
| **Teclado de Voz Opcional (IME)** | Inserção direta via `commitText()`, seletor rápido de idioma (`PT`, `EN`, `ES`, `AUTO`) e retorno automático ao teclado anterior. |

---

## 📚 Páginas da Wiki

- **[Arquitetura e Modelos de IA](Arquitetura-e-Modelos)** — Como funcionam o Sherpa-ONNX, Whisper INT8, chunking de falas longas, Goertzel 60 FPS e Qwen 2.5 com trava de fidelidade.
- **[Guia de Instalação e Uso](Guia-de-Instalacao-e-Uso)** — Passo a passo de instalação do APK, permissões, download dos modelos e compilação a partir do código-fonte.
- **[Releases (Download do APK)](https://github.com/paulohcprado/canarinho/releases)** — Baixe a pré-release mais recente (`Canarinho-v0.11-alpha-arm64.apk`).
