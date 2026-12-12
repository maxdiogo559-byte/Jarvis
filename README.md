# JARVIS Android

Projeto Android nativo com WebView que empacota a interface HTML do JARVIS.

## Gerar APK automaticamente
1. Abra a aba **Actions** e execute **Build JARVIS APK** (ou aguarde o build automático após o push).
2. Ao terminar, abra a execução e baixe o artefato **JARVIS-debug-APK**. Dentro dele estará `app-debug.apk`.

## Observações
- O app pede permissão de microfone.
- O reconhecimento de voz depende do suporte do WebView/serviços de voz instalados no Android.
- Os controles de Wi-Fi, Bluetooth, lanterna e outros da página original continuam sendo demonstrações; não controlam diretamente o Android.