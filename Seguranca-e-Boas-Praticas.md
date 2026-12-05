# 🛡️ Segurança & Boas Práticas / Security & Best Practices

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

O **Canarinho** adota padrões de mercado de engenharia Android e *DevSecOps* no GitHub para garantir que privacidade e segurança sejam verificáveis — não apenas promessas.

### 1. Hardening Android (*Privacy by Design*)
- **Zero Acessibilidade e Zero Armazenamento Amplo:** nunca solicita `BIND_ACCESSIBILITY_SERVICE`, `MANAGE_EXTERNAL_STORAGE` ou `READ_EXTERNAL_STORAGE`.
- **Backup em Nuvem Desativado:** `android:allowBackup="false"`, `data_extraction_rules.xml` (Android 12+) e `backup_rules.xml` (Android 8–11) impedem que preferências ou transcrições saiam do aparelho.
- **HTTPS Obrigatório (`network_security_config.xml`):** `cleartextTrafficPermitted="false"` bloqueia qualquer tráfego HTTP sem criptografia em todo o aplicativo.
- **Isolamento de Componentes:** broadcasts internos registrados com `ContextCompat.RECEIVER_NOT_EXPORTED`; campo de contexto pessoal marcado com `importantForAutofill="no"`.
- **Proteção contra Consumo de Dados Móveis:** `ACCESS_NETWORK_STATE` (permissão normal) detecta Wi-Fi ilimitado vs. dados móveis/rede tarifada, exigindo **2 confirmações** para baixar modelos fora do Wi-Fi e oferecendo a fila automática **Aguardar Wi-Fi**.
- **Downloads Resilientes:** validação de status HTTP (`200..299`), escrita atômica em `.tmp` com limpeza em caso de falha e verificação de assinatura de release (`v2`/`v3`) + checksum **SHA-256** publicado na aba Releases.

### 2. Controles Automatizados no GitHub (*DevSecOps*)
- **[SECURITY.md](https://github.com/paulohcprado/canarinho/blob/main/SECURITY.md):** política bilíngue de divulgação responsável com SLA inicial de 72h.
- **Private Vulnerability Reporting:** canal privado habilitado na aba *Security* para relatos confidenciais.
- **CodeQL SAST (`.github/workflows/codeql.yml`):** varredura estática semanal e em todo push/PR para `java-kotlin` (0 alertas).
- **Banco Adaptativo Local Criptografável (`v0.12-alpha`):** o SQLite `canarinho_adaptive_ml.db` guarda apenas padrões textuais e métricas numéricas (zero áudio), respeita o limite máximo de MB configurado (com poda LFU + `VACUUM`), pode ser desligado/limpo a qualquer momento e exporta backups `.canarinhodb` com **AES-256-GCM + PBKDF2-HMAC-SHA256 (100.000 iterações)** via SAF.
- **Leitor de Tela em RAM (`v0.13-alpha`):** capturas `MediaProjection` sob demanda respeitam `FLAG_SECURE` de bancos/senhas, nunca são salvas em disco e são apagadas da RAM logo após o OCR offline.
- **Android CI, 31 Testes Automatizados & Guardrails de Privacidade (`.github/workflows/android-ci.yml`):** executa `:app:testDebugUnitTest` (31 testes unitários e integrados), compila `:app:assembleDebug`, exige `:app:lintDebug` com **0 erros** e falha automaticamente o build se alguém tentar adicionar permissões invasivas ou enfraquecer `allowBackup="false"` / `cleartextTrafficPermitted="false"`.
- **Dependabot Alerts & Updates (`.github/dependabot.yml`):** monitoramento contínuo de CVEs em `gradle` e `github-actions`.
- **Secret Scanning:** ativo na aba *Security* para impedir vazamento acidental de chaves ou credenciais.

### 3. Governança Open-Source
- **[CODE_OF_CONDUCT.md](https://github.com/paulohcprado/canarinho/blob/main/CODE_OF_CONDUCT.md)** (Contributor Covenant v2.1)
- **[CONTRIBUTING.md](https://github.com/paulohcprado/canarinho/blob/main/CONTRIBUTING.md)**
- **Issue Forms estruturados em YAML** (`.github/ISSUE_TEMPLATE/*.yml` + `config.yml`), **PR Template** bilíngue e **`.editorconfig`**.

---

## 🇺🇸 English

**Canarinho** enforces industry-standard Android security and GitHub *DevSecOps* practices so privacy and safety are verifiable in code — never just claims.

### 1. Android Hardening (*Privacy by Design*)
- **Zero Accessibility & Zero Broad Storage:** never requests `BIND_ACCESSIBILITY_SERVICE`, `MANAGE_EXTERNAL_STORAGE`, or `READ_EXTERNAL_STORAGE`.
- **Cloud Backup Disabled:** `android:allowBackup="false"`, `data_extraction_rules.xml` (Android 12+), and `backup_rules.xml` (Android 8–11) prevent local preferences or transcripts from leaving the device.
- **Strict HTTPS-Only (`network_security_config.xml`):** `cleartextTrafficPermitted="false"` blocks cleartext HTTP across the entire app.
- **Component Isolation:** internal broadcasts registered with `ContextCompat.RECEIVER_NOT_EXPORTED`; personal context input marked `importantForAutofill="no"`.
- **Mobile Data Guard:** `ACCESS_NETWORK_STATE` (normal permission) distinguishes unmetered Wi-Fi from cellular/metered networks, requiring **2 explicit confirmations** before downloading on mobile data and providing an automatic **Wait for Wi-Fi** queue.
- **Resilient Downloads:** HTTP `200..299` verification, atomic `.tmp` writes with automatic cleanup on failure, `v2`/`v3` release signing, and published **SHA-256** checksums on GitHub Releases.

### 2. Automated GitHub Controls (*DevSecOps*)
- **[SECURITY.md](https://github.com/paulohcprado/canarinho/blob/main/SECURITY.md):** bilingual coordinated disclosure policy with 72-hour initial acknowledgement target.
- **Private Vulnerability Reporting:** enabled under GitHub's *Security* tab.
- **CodeQL SAST (`.github/workflows/codeql.yml`):** weekly & per-push/PR `java-kotlin` static analysis (0 alerts).
- **Encrypted Local Adaptive DB (`v0.12-alpha`):** `canarinho_adaptive_ml.db` stores only compact text patterns and numeric metrics (zero audio), enforces the user's configured MB cap via LFU+time-decay pruning + `VACUUM`, can be toggled off/wiped anytime, and exports `.canarinhodb` files with **AES-256-GCM + PBKDF2-HMAC-SHA256 (100,000 iterations)** via SAF.
- **RAM-Only Screen Reader (`v0.13-alpha`):** on-demand `MediaProjection` captures respect `FLAG_SECURE` automatically, never write screenshots to disk, and wipe RAM immediately after offline OCR.
- **Android CI, 31 Automated Tests & Privacy Guardrails (`.github/workflows/android-ci.yml`):** runs `:app:testDebugUnitTest` (31 unit & integration tests), builds `:app:assembleDebug`, enforces 0-error `:app:lintDebug`, and automatically fails builds if intrusive permissions or weaker backup/cleartext settings are ever introduced.
- **Dependabot Alerts & Updates (`.github/dependabot.yml`):** continuous CVE monitoring for `gradle` and `github-actions`.
- **Secret Scanning:** enabled to prevent accidental credential exposure.

### 3. Open-Source Governance
- **[CODE_OF_CONDUCT.md](https://github.com/paulohcprado/canarinho/blob/main/CODE_OF_CONDUCT.md)** (Contributor Covenant v2.1)
- **[CONTRIBUTING.md](https://github.com/paulohcprado/canarinho/blob/main/CONTRIBUTING.md)**
- **Structured YAML Issue Forms** (`.github/ISSUE_TEMPLATE/*.yml` + `config.yml`), bilingual **PR Template**, and **`.editorconfig`**.
