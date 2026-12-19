# Agente Hook Trello

Serviço em **Python** e **Flask** que recebe eventos via webhook do **Trello**, analisa cards com um agente baseado em **LLM (OpenAI)** e publica revisões/comentários automatizados de volta nos cards.

## Arquitetura e Estrutura

- `main.py` — Servidor Flask para recebimento de webhooks e orquestração do fluxo.
- `config.py` — Carregamento de variáveis de ambiente (`python-dotenv`).
- `agent/` — Cliente LLM (`llm_client.py`), prompts (`prompt.py`) e lógica de revisão (`reviewer.py`).
- `trello/` — Integração com a API REST do Trello (`client.py`) e parser de payloads (`parser.py`).
- `logs/` — Configuração de logging estruturado (`logger.py`).
- `Dockerfile` — Empacotamento da aplicação para execução em container.

## Como executar

```bash
pip install -r requirements.txt
python main.py
```
