# OLAVO PONTO — APK (Android)

Repositório público só para **distribuir o APK** do app de ponto do Centro Clínico
Olavo Schermer. O código-fonte não fica aqui.

## Baixar a versão mais recente

https://github.com/kluferso/olavoponto-apk/releases/latest/download/OLAVO-PONTO.apk

Esse link nunca muda: sempre aponta para o APK mais recente. O botão
**“Baixar o app OLAVO PONTO”** no painel web
(https://olavoponto-web.pages.dev) abre exatamente este release — no celular ele
aparece como popup automático e no desktop como QR Code.

## Como instalar

1. Abra o link pelo navegador do celular (Chrome recomendado).
2. Se o Android avisar sobre arquivo perigoso/fonte desconhecida, escolha
   **Manter arquivo** → **Instalar mesmo assim**. É normal: o app não vem da Play
   Store enquanto a distribuição é por APK.
3. Se você tinha uma versão antiga **instalada por build de teste**, desinstale antes
   e instale do zero — versões assinadas com chaves diferentes não se atualizam
   por cima (o Android bloqueia com “app não instalado”).
4. Abra o app, entre com o mesmo e-mail e senha do cadastro no sistema.

## Requisitos

- Android 7.0 ou superior (API 24).
- GPS ligado e estar dentro da cerca virtual da unidade para bater ponto
  (fora dela, use o fluxo “excepcional” com justificativa).
- ~45 MB (o APK traz apenas as arquiteturas ARM reais; emulador x86 não instala).

## Segurança

- Tráfego somente HTTPS para a API.
- Tokens de sessão no cofre do aparelho (Keystore), nunca em armazenamento comum.
- Bloqueio de captura de tela e de gravação de tela dentro do app.
- Desbloqueio por digital/Face ID ou PIN do aparelho (opcional, em Perfil → Segurança).
- Batidas suspeitas (deslocamento impossível, GPS simulado, aparelho emulado) são
  marcadas para conferência humana no painel de gestão — o servidor decide, o app
  apenas informa.

## Versão instalada

Consulte **Perfil → Sobre** dentro do app, ou a tag do último release aqui.
Para atualizar, basta instalar o APK novo por cima (mesma chave de assinatura).
