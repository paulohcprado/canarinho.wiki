# 🐤 Bem-vindo à Wiki do Canarinho

> **“Nenhuma aplicação de alto desempenho deveria estar acima da segurança. Essa é nossa cultura e nossa vanguarda.”**

O **Canarinho** (`com.pcestari.flowlocal`) é um aplicativo Android de ditado por voz **100% offline, gratuito e de código aberto**, construído sob a cultura **Privacy by Design**. Ele transcreve falas curtas ou longas diretamente no processador do celular — sem enviar áudio para a nuvem, sem `AccessibilityService` e sem bloquear aplicativos bancários (como o Nubank).

---

## 🔒 Privacy by Design como Cultura

Desde a primeira linha de código, o Canarinho incorpora os **7 princípios de Privacy by Design** (criados por **Ann Cavoukian** nos anos 1990 e base da **LGPD** e do **GDPR**). Segurança e desempenho caminham juntos em **soma positiva** — nunca às custas da privacidade do usuário.

➡️ Leia o guia completo: **[Privacy by Design no Canarinho](Privacy-by-Design)**

---

## 💚 Gratuito e Código Aberto para Sempre

Inspirado pela filosofia do **software livre**, do **Linux** e da transparência auditável (**Licença MIT**), o Canarinho sempre será gratuito e aberto.

➡️ Conheça nossa motivação e como participar: **[Sobre, História e Software Aberto](Sobre-Historia-e-Software-Aberto)**

---

## 🚀 Principais Recursos (`v0.11-alpha`)

| Recurso | Descrição |
|---|---|
| **Interface em 4 Abas** | **Início**, **Modelos**, **Dúvidas/Suporte** (direto para GitHub Issues) e **Sobre/Manifesto**. |
| **Botão Flutuante Sob Demanda** | Liga/desliga no app, pelo bloco **Pílula Canarinho** nas Configurações Rápidas ou segurando a pílula por ~1 s. |
| **Início Automático após Reinício** | Reativa a pílula automaticamente com **atraso de 1 minuto (60 s)** após o aparelho reiniciar. |
| **Fluxo Copiar + Enviar** | Copia a transcrição para a área de transferência, salva no card **Última Transcrição** e mostra um chip flutuante com **Copiar** e **Enviar**. |
| **Falas Longas Sem Corte** | Divide automaticamente áudios acima de 26 s em pausas naturais de silêncio (superando o limite de 30 s do Whisper). |
| **Espectro Real a 60 FPS** | Analisador Goertzel de 7 bandas da voz humana (160 Hz – 3600 Hz) com *noise gate* adaptativo. |
| **Progresso em Porcentagem (`0%` → `100%`)** | Anel circular dourado exibindo em tempo real o avanço do processamento. |
| **Corretor Contextual Offline (IA Local)** | Qwen 2.5 (0.5B / 1.5B) determinístico com **trava matemática de fidelidade** e dicionário de termos pessoais. |
| **Modo Híbrido (`Small` + `Turbo`)** | Alterna automaticamente entre **Small** (comandos ≤ 3,5 s) e **Turbo** (frases longas/complexas). |
| **Teclado de Voz Opcional (IME)** | Inserção direta via `commitText()`, seletor rápido de idioma (`PT`, `EN`, `ES`, `AUTO`) e retorno automático ao teclado anterior. |

---

## 📚 Páginas da Wiki

- **[🔒 Privacy by Design](Privacy-by-Design)** — Os 7 princípios fundamentais (Ann Cavoukian / LGPD / GDPR) aplicados no Canarinho.
- **[💚 Sobre, História e Software Aberto](Sobre-Historia-e-Software-Aberto)** — A história do projeto, por que sempre será gratuito e aberto (cultura Linux / MIT) e como contribuir.
- **[🧠 Arquitetura e Modelos de IA](Arquitetura-e-Modelos)** — Detalhes técnicos do Sherpa-ONNX, Whisper INT8, chunking, Goertzel 60 FPS e Qwen 2.5.
- **[📲 Guia de Instalação e Uso](Guia-de-Instalacao-e-Uso)** — Passo a passo de instalação do APK, permissões e compilação.
