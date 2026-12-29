# Landing page João Basílio

Página de tráfego pago do João Basílio, psicólogo (CRP 04/67869). Feita pela OUTRO LINK.

## Arquivos

- `index.html`: a página inteira, com fotos e fontes dentro
- `compartilhar.jpg`: imagem que aparece quando o link é enviado no WhatsApp e nas redes

## Configurar a medição

No começo do `index.html`, em `window.CONFIG`, preencha entre as aspas:

- `metaPixelId`: Pixel da Meta
- `ga4Id`: Google Analytics
- `googleAdsId` e `googleAdsConversao`: Google Ads

Campo vazio deixa a ferramenta desligada. O aviso de cookies só aparece quando há alguma preenchida.

## Links dos anúncios

- `?utm_content=nome-do-anuncio` coloca "(ref. nome-do-anuncio)" no fim da mensagem do WhatsApp
- `?t=2` e `?t=3` abrem os outros títulos de teste

## Trocar de domínio

Atualize `og:url` e `og:image` no `index.html`.
