# Entre Nós — Android WebView

Aplicativo Android que abre `https://rodrigomeckel.github.io/n-s-app/` em tela cheia usando WebView.

## Recursos incluídos
- JavaScript e armazenamento local do navegador habilitados.
- Cookies e sessões habilitados.
- Seleção de arquivos pelo seletor nativo do Android para formulários de upload (`input type="file"`), incluindo fotos quando o site solicita imagens.
- Navegação pelo botão Voltar do Android.
- Links externos tratados pelo Android.
- Recarregamento e persistência do estado durante mudanças de configuração.

## Gerar o APK pelo GitHub (sem instalar Android Studio)
1. Crie um repositório GitHub vazio chamado `entre-nos-android`.
2. Extraia este ZIP e envie **todo o conteúdo** para a raiz do repositório (incluindo a pasta `.github`).
3. Abra a aba **Actions** do repositório.
4. Se necessário, habilite GitHub Actions e execute **Build Entre Nós APK** em **Run workflow**.
5. Quando terminar, abra a execução concluída e baixe o artefato **Entre-Nos-APK**. Dentro dele estará `app-debug.apk`.

## Gerar localmente
Abra a pasta no Android Studio e aguarde a sincronização do Gradle. Depois execute `gradle assembleDebug` com Android SDK instalado. O APK ficará em `app/build/outputs/apk/debug/app-debug.apk`.

## Observação importante
O aplicativo exibe o site hospedado. Recursos como login, salvamento de dados, notificações e envio efetivo das fotos continuam dependendo da implementação e dos serviços do próprio site. O WebView disponibiliza o seletor nativo de arquivos, mas não altera funcionalidades que o site ainda não implemente.
