# Cidade Viva API

Servidor seguro para conversar com NPCs usando Gemini.

## Render
- Build Command: `npm install`
- Start Command: `npm start`

## Variável secreta
Configure `GEMINI_API_KEY` no painel do Render em Environment.
Nunca coloque a chave neste repositório.

## Rotas
- `GET /health`
- `POST /api/chat` com JSON: `{"message":"Oi","npcName":"Lia","personality":"curiosa"}`
