# Gestão Esmeralda

Sistema de controle de estoque em FastAPI, com painel web.

## Funcionalidades

- **Produtos**: cadastro com código, categoria, unidade, preço de custo/venda e estoque mínimo.
- **Movimentações**: entrada, saída (bloqueia saída maior que o saldo) e ajuste de inventário, com histórico.
- **Painel**: total de produtos e itens, valor do estoque (custo e venda), alerta de estoque baixo e últimas movimentações.

## Rodar localmente

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

- Painel: http://localhost:8000/
- Documentação da API: http://localhost:8000/docs

## Deploy no Render

- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

Os dados ficam em SQLite (`esmeralda.db`). No plano gratuito do Render o disco é apagado a
cada novo deploy/reinício. Para guardar os dados de forma permanente, adicione um
*Persistent Disk* e aponte a variável de ambiente `ESMERALDA_DB` para ele
(ex.: `/var/data/esmeralda.db`).

## Endpoints principais

| Método | Caminho | Descrição |
|---|---|---|
| GET | `/api/status` | Verifica se a API está no ar |
| GET/POST | `/api/produtos` | Lista (com `?busca=`) / cadastra produtos |
| GET/PUT/DELETE | `/api/produtos/{id}` | Consulta, edita ou exclui |
| GET/POST | `/api/movimentacoes` | Histórico / registra entrada, saída ou ajuste |
| GET | `/api/resumo` | Totais, valor do estoque e itens abaixo do mínimo |
