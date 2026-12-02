====================================================
Android TV - Launcher Android TV para TV Box
====================================================

Este projeto e um aplicativo Android nativo (Kotlin) que:
- Lista APENAS os aplicativos ja instalados na sua TV Box;
- Nao exibe anuncios, filmes ficticios ou recomendacoes pesadas;
- Suporta navegacao completa por controle remoto (D-Pad);
- Pode ser definido como Tela Inicial padrao (CATEGORY_HOME).

COMO GERAR O ARQUIVO .APK PARA INSTALAR NA TV BOX:

OPCAO 1 - Sem instalar programas (via GitHub Actions, gratis):
1. Crie um repositorio gratuito no GitHub e envie todos os arquivos desta pasta.
2. Abra a aba "Actions" no repositorio e clique em "Run workflow" (ou faca um push).
3. Em ~2 minutos, baixe o arquivo "TVBox-AndroidTV-Launcher-APK" (app-debug.apk).

OPCAO 2 - No seu computador (Android Studio):
1. Extraia este ZIP e abra a pasta no Android Studio.
2. Aguarde a sincronizacao do Gradle.
3. No menu superior: Build -> Build Bundle(s) / APK(s) -> Build APK(s).
4. O arquivo estara em: app/build/outputs/apk/debug/app-debug.apk

COMO INSTALAR NA TV BOX:
- Via Pendrive: Copie o app-debug.apk para o pendrive, conecte na TV Box e abra pelo Gerenciador de Arquivos.
- Via ADB: adb install -r app-debug.apk
- Depois pressione o botao HOME do controle e escolha "Android TV" como "Sempre".
