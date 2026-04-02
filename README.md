# TF Node.js + Express

Servidor simples com GET e POST usando Express.

## Como rodar

npm install
node server.js

## Testes

GET:
curl "http://localhost:3000/rota?nome=Carol"

POST:
curl -X POST http://localhost:3000/rota \
  -H "Content-Type: application/json" \
  -d '{"nome":"Carol"}'