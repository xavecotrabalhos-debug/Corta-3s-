# Corta 3s — site instalável

Aplicativo web progressivo (PWA) para Android. Selecione vários vídeos, recorte os primeiros 3 segundos e grave os trechos em sequência.

## Como instalar no Android
1. Abra o site publicado pelo GitHub Pages no Google Chrome.
2. Toque no menu ⋮.
3. Escolha **Instalar app** ou **Adicionar à tela inicial**.

## Publicação
1. Abra **Settings → Pages** neste repositório.
2. Em **Build and deployment**, escolha **GitHub Actions** como Source.
3. O workflow publica automaticamente o site a cada atualização em `main`.

## Compatibilidade e formato
- Processamento local no aparelho, sem enviar os vídeos para servidor.
- Usa Canvas CaptureStream + MediaRecorder do navegador.
- Exporta **WebM**, não MP4. O suporte a codecs e áudio depende do Android/navegador.
- Mantenha a página em primeiro plano durante o processamento.
- Não é um APK nativo: é um PWA instalável pelo Chrome.
