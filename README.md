[Kwai Profile Scraper](https://apify.com/luan.r.dev/kwai-profile-scraper?fpr=data)

Este Actor realiza scraping de perfis do Kwai, extraindo informações essenciais de cada usuário.

---

## Descrição

Extrai dados de perfil de um ou mais usuários do Kwai, como:

- **url**: Página de perfil no Kwai
- **profilePage**: Identificador principal da página
- **identifier**: ID interno do usuário
- **username**: Nome de usuário (alternateName)
- **displayName**: Nome exibido
- **biography**: Texto da bio
- **avatar**: URL da imagem de perfil
- **followersCount**: Número de seguidores
- **likesCount**: Número de curtidas totais
- **postsCount**: Número de postagens/video uploads
- **sameAs**: Lista de URLs alternativas do perfil
- **totalVideos**: Quantidade de vídeos publicados

---

## Input

O `input.json` deve conter uma propriedade `urls` com um array de strings, cada qual uma URL de perfil Kwai:

```
{
  "urls": [
    "https://www.kwai.com/@KwaiBrasilOficial",
    "https://www.kwai.com/@kimkataguiri"
  ]
}
```