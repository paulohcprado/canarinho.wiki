# 🔒 Privacy by Design no Canarinho

> **“Nenhuma aplicação de alto desempenho deveria estar acima da segurança. Essa é nossa cultura e nossa vanguarda.”**

---

## O que é *Privacy by Design*?

**Privacy by Design** (*“privacidade desde a concepção”*) é a prática de incorporar a proteção de dados pessoais e a privacidade desde o início de qualquer projeto, sistema, produto ou processo — em vez de adicioná-las apenas depois de prontos.

O conceito foi criado na década de 1990 por **Ann Cavoukian** e é a base de normas modernas de proteção de dados, como a **LGPD** (Lei Geral de Proteção de Dados, no Brasil) e o **GDPR** (Regulamento Geral sobre a Proteção de Dados, na Europa).

---

## Os 7 Princípios Fundamentais aplicados no Canarinho

### 1. Proativo e não reativo
*Previne riscos à privacidade antes que problemas aconteçam.*
- No Canarinho, eliminamos de raiz `AccessibilityService` (`BIND_ACCESSIBILITY_SERVICE`) e permissões amplas de arquivos (`MANAGE_EXTERNAL_STORAGE` / `READ_EXTERNAL_STORAGE`). Assim, o app nunca tem acesso ao conteúdo da sua tela, senhas ou dados bancários — e evita bloqueios em apps como o Nubank.

### 2. Privacidade como padrão (*Privacy by Default*)
*Protege os dados automaticamente sem exigir que o usuário altere configurações.*
- Sem login, sem conta, sem telemetria e sem servidores remotos: desde o primeiro toque, toda transcrição de áudio e correção contextual acontece **100% offline** no seu próprio celular.

### 3. Privacidade incorporada ao design
*Faz parte da estrutura do produto ou serviço, não de um ajuste externo.*
- Os motores de IA (**Sherpa-ONNX + Whisper INT8** e **MediaPipe + Qwen 2.5**) são integrados nativamente ao app (`arm64-v8a`), com modelos isolados no diretório privado do aplicativo (`context.getExternalFilesDir("models")`).

### 4. Funcionalidade total (soma positiva)
*Busca atender aos objetivos do produto e proteger a privacidade ao mesmo tempo, sem abrir mão de nenhum dos dois.*
- Recusamos a falsa escolha entre “qualidade de ditado” e “segurança”. Entregamos transcrição em português de alta precisão, suporte a falas longas sem corte (1 min, 5 min+), espectro real a 60 FPS e revisão contextual local **mantendo privacidade total**.

### 5. Segurança de ponta a ponta
*Protege os dados durante todo o ciclo de vida, da coleta ao descarte.*
- O áudio capturado pelo microfone permanece apenas em buffers voláteis de memória RAM (`ShortArray`) durante a gravação e é imediatamente descartado ao final da transcrição. Nenhum arquivo de áudio é salvo em disco nem enviado pela rede.

### 6. Visibilidade e transparência
*Deixa claro para o usuário como e por que os dados são tratados.*
- Todo o código-fonte é público sob **Licença MIT** no GitHub para auditoria aberta.
- Durante o uso, o app mostra claramente quando está gravando (espectro real reativo à voz), quando está processando (anel de progresso `0%` → `100%`) e mantém notificação transparente enquanto a pílula está ativa.

### 7. Respeito pela privacidade do usuário
*Coloca os interesses e o controle do titular dos dados em primeiro lugar.*
- Você decide exatamente quando ativar ou ocultar a pílula (toque longo de ~1 s ou Configurações Rápidas), quais modelos instalar, se deseja ativar ou desligar a IA contextual e se quer início automático após reiniciar o aparelho.
