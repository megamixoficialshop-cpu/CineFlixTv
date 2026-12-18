# CineFlixTv — projeto Android + Windows

Aplicativo reprodutor IPTV com identidade própria e autenticação Xtream Codes. O usuário informa o endereço do servidor, usuário e senha fornecidos pelo seu provedor. O projeto não inclui listas, canais, filmes ou credenciais.

## O que está implementado
- Tela de login Xtream Codes (`player_api.php`).
- Leitura das categorias e listagens de TV ao vivo, filmes e séries.
- Player HTML5 com HLS.js quando o formato HLS é compatível.
- Interface adaptável para desktop e celular, logotipo vetorial CineFlixTv.
- Empacotamento Windows via Electron + electron-builder.
- Base Android via Capacitor com o recurso CapacitorHttp habilitado para contornar restrições CORS comuns em WebView.

## Requisitos
- Node.js 20 ou superior e npm.
- Para Android: Android Studio, Android SDK, JDK 17 ou compatível com a versão instalada do Android Gradle Plugin.
- Para Windows: Windows 10/11 para gerar o instalador NSIS (a compilação Windows deve ser feita no Windows).

## Executar no Windows durante desenvolvimento
```bash
npm install
npm start
```

## Gerar instalador Windows (.exe)
Em um computador Windows:
```powershell
npm install
npm run build:win
```
O instalador será criado em `dist/`.

## Preparar Android (.apk)
```bash
npm install
npx cap add android
npm run cap:sync
npx cap open android
```
No Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s). O APK de debug normalmente fica em `android/app/build/outputs/apk/debug/`.

Para sincronizar alterações posteriores em `www/`:
```bash
npm run cap:sync
```

## Observações importantes
- O aplicativo é um player; o usuário precisa ter uma assinatura e credenciais válidas de um serviço IPTV autorizado.
- A API Xtream não é padronizada por todos os provedores. Alguns servidores podem bloquear requisições, usar caminhos diferentes, ou retornar streams em formatos que variam por dispositivo.
- O projeto atual implementa reprodução de streams ao vivo, filmes e séries como itens de catálogo. A navegação de temporadas/episódios de séries e EPG/guia de programação podem exigir adaptação à resposta específica do servidor.
- As credenciais só são salvas localmente se o usuário marcar “Salvar acesso neste dispositivo”. Para distribuição comercial, recomenda-se acrescentar armazenamento seguro nativo (Android Keystore / Windows Credential Manager), política de privacidade, assinatura do instalador e testes em dispositivos reais.
- Use apenas conteúdo que você tenha direito de acessar e distribuir. O app não fornece nem desbloqueia canais.

## Gerar APK e EXE automaticamente (sem instalar SDK localmente)
1. Crie um repositório no GitHub e envie todos os arquivos deste projeto.
2. Abra a aba **Actions** e selecione **Build CineFlixTv installers**.
3. Clique em **Run workflow**.
4. Ao terminar, abra a execução e baixe os artefatos `CineFlixTv-Android-APK` e `CineFlixTv-Windows-EXE`.

O APK gerado pelo fluxo é de depuração (debug), adequado para testes. Para publicar na Play Store ou distribuir amplamente, configure assinatura Android (keystore) e assinatura do instalador Windows.
