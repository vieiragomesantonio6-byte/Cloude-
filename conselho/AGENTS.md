# Conselho de IAs

Para consultar o conselho (várias IAs + juiz), execute nesta pasta:

    python painel.py --pergunta "assunto sem dados pessoais"

O painel visual fica em http://127.0.0.1:8777 (`python painel.py`).

Regras: custo zero (não configurar chaves de API pagas); nunca enviar dados de pacientes,
CPF, CNS ou dados de funcionários às IAs; ChatGPT/Codex não são consultados.

`config.json`, `dados.json` e `resultados/` são locais e não vão para o Git.
