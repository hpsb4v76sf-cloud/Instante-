# INSTANTE — versão web para instalar no iPhone

Esta é uma primeira versão utilizável como PWA (web app). Não é ainda um widget nativo do iOS.

## Instalar usando apenas o iPhone

O Safari só oferece "Adicionar à Tela de Início" para um site servido por HTTPS. Portanto, primeiro é preciso publicar estes arquivos num endereço HTTPS.

### Opção simples: GitHub Pages (gratuito)
1. No Safari, entre em https://github.com e crie uma conta ou entre.
2. Crie um repositório público chamado `instante`.
3. Escolha **Add file → Upload files** e envie `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png` e `icon-512.png` (os cinco arquivos da pasta).
4. Faça **Commit changes**.
5. Abra **Settings → Pages** do repositório.
6. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/(root)` e salve.
7. Aguarde a publicação e abra o endereço `https://SEU-USUARIO.github.io/instante/` no Safari.
8. Toque em Compartilhar → **Adicionar à Tela de Início** → Adicionar.

## O que a versão faz
- Cria registros com título, texto, pasta, data e hora.
- Sugere um título a partir do começo do texto; você pode escrever outro.
- Filtra por Pensamentos, Ideias e Diário.
- Salva os dados no armazenamento local do navegador (localStorage).
- A interface básica fica disponível offline depois da primeira carga, quando o service worker estiver ativo.

## Limitações importantes
- Os registros ficam neste aparelho/navegador. Não há sincronização ou backup automático.
- Limpar dados do Safari pode apagar os registros. Exporte/backup ainda não está implementado.
- O botão do widget nativo na tela inicial não está incluído nesta versão web.
- Evite guardar informações sensíveis nesta versão inicial.
