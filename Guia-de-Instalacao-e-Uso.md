# 📲 Guia de Instalação e Uso

## Requisitos
- Smartphone Android **8.0 (API 26) ou superior** com arquitetura **`arm64-v8a`**.
- Espaço livre: ~250 MB (Whisper Small), ~850 MB (Whisper Turbo) e opcionalmente ~550 MB a 1,6 GB para o Corretor Contextual Qwen 2.5.

---

## Passo a passo de instalação

1. Baixe o arquivo **`Canarinho-v0.11-alpha-arm64.apk`** na página de **[Releases](https://github.com/paulohcprado/canarinho/releases)**.
2. Toque no APK para instalar. *(Se você instalou anteriormente uma versão `debug`, desinstale-a antes de instalar a versão assinada de release).*
3. Abra o **Canarinho** e conceda apenas as 2 permissões necessárias:
   - **Microfone** (`RECORD_AUDIO`)
   - **Sobreposição** (`SYSTEM_ALERT_WINDOW`)
   - *Nenhuma permissão de Acessibilidade ou Armazenamento é solicitada.*
4. Em **2. Modelo de Voz (Offline)**, selecione **Whisper Turbo INT8** (recomendado para português) e toque em **Baixar**.
5. *(Opcional)* Em **3. Corretor Contextual Offline**, baixe o **Qwen 2.5 1.5B** (ou **0.5B**) e adicione termos frequentes no campo **Contexto / termos pessoais**.

---

## Como usar no dia a dia

### Botão Flutuante (Modo Principal Alfa)
1. Ative a chave **Botão Flutuante (Sob Demanda)** no app — ou adicione o bloco **Pílula Canarinho** nas **Configurações Rápidas** do Android.
2. Toque na pílula para começar a gravar (o espectro dourado acompanha sua voz em tempo real).
3. Fale livremente — mesmo falas longas acima de 1 minuto são divididas e transcritas integralmente.
4. Toque novamente para finalizar: o anel mostra a porcentagem (`0%` → `100%`) e, ao terminar:
   - O texto é **copiado automaticamente para a área de transferência**;
   - Um chip flutuante aparece no topo por alguns segundos com prévia + botões **Copiar** e **Enviar**;
   - O texto também fica salvo no card **Última Transcrição** dentro do app.
5. **Ocultar rapidamente:** segure a pílula por ~1 segundo (ou toque no bloco **Pílula Canarinho** nas Configurações Rápidas / na notificação).
6. **Após reiniciar o celular:** com a opção **Iniciar após reiniciar o celular (atraso de 1 min)** ligada, a pílula volta automaticamente 60 segundos após o sistema inicializar.

---

## Compilando a partir do código-fonte

1. Instale **JDK 17+**, **Android SDK** (`compileSdk 35`, `minSdk 26`) e **Gradle 8.7+**.
2. Gere uma keystore de release (`canarinho-release.jks`) e crie `keystore.properties` na raiz do projeto:

```properties
storeFile=canarinho-release.jks
storePassword=SUA_SENHA_STORE
keyAlias=canarinho
keyPassword=SUA_SENHA_KEY
```

3. Execute o build e instale via ADB:

```bash
git clone https://github.com/paulohcprado/canarinho.git
cd canarinho
./gradlew assembleRelease
adb install -r app/build/outputs/apk/release/app-release.apk
```
