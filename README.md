# API exclusiva de Anime e Dorama

Projeto independente da API geral de providers. Contém somente adapters de anime, donghua e dorama.

## Rotas

- `GET /api/v1/providers`
- `POST /api/v1/providers/:providerId/streams`
- `POST /api/v1/search` — aceita até 8 providers por lote
- `GET /api/v1/openapi.json`

## Execução local

```bash
npm install
node index.js
```

A porta padrão da cópia local é `7102`. Nenhuma alteração ou publicação na API geral está incluída neste projeto.
