# Gym4Me — Site + App (PWA sem loja) pelo GitHub

Pacote pronto para publicar o **Gym4Me** gratuitamente no **GitHub Pages** e instalar no celular como aplicativo (**PWA**, sem Play Store / App Store).

## Arquivos incluídos
- `index.html` — aplicativo completo (146 exercícios, mapa muscular interativo, Coach IA Gemini opcional, cargas, trocas por 3 motivos, exclusão definitiva, Shorts, ExerciseDB e evolução preservada).
- `manifest.json` — configuração de aplicativo (ícone, nome, modo tela cheia).
- `sw.js` — Service Worker para carregamento rápido e suporte básico offline.
- `icon-192.png` e `icon-512.png` — ícones do aplicativo.

## Passo 1 — Criar o repositório no GitHub
1. Acesse https://github.com/new
2. Dê o nome **`gym4me`**, deixe como **Public** e clique em **Create repository**.
3. Clique em **uploading an existing file**.
4. Arraste **todos os arquivos desta pasta** (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`).
5. Clique em **Commit changes**.

## Passo 2 — Publicar o site (GitHub Pages)
1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment → Source**, selecione **Deploy from a branch**.
3. Escolha a branch **`main`** e a pasta **`/ (root)`**, depois clique em **Save**.
4. Aguarde ~1 minuto e acesse o link gerado: `https://SEU-USUARIO.github.io/gym4me/`

*(Nesse endereço HTTPS oficial, os **YouTube Shorts** embutidos já carregam sem o Erro 153!)*

## Passo 3 — Instalar como APP no celular (sem loja)
- **Android (Chrome):** abra o link → toque no menu `⋮` → **Instalar aplicativo** (ou *Adicionar à tela inicial*).
- **iPhone (Safari):** abra o link → toque em **Compartilhar** → **Adicionar à Tela de Início**.

## Próximo passo opcional (APK Android)
Se depois você quiser um arquivo **`.apk`** nativo para instalar direto sem depender do navegador, basta usar o **PWABuilder** (`https://www.pwabuilder.com/`) colando a URL do seu GitHub Pages — ou configurar **Capacitor** no próprio repositório com GitHub Actions.
