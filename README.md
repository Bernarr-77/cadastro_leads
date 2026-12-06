# API de Leads (CRM)

API REST em FastAPI para gerenciar leads, com validação de dados, paginação e busca. O projeto também serve para medir, em uma base de 30.000 registros, o efeito de um índice B-tree no SQLite.

## Decisões técnicas

* **Validação de contratos (Pydantic):** e-mails inválidos e telefones fora do padrão E.164 são barrados antes de chegar ao banco.
* **Paginação:** `LIMIT` e `OFFSET` aplicados direto na query SQL, para que o tamanho da resposta seja previsível.
* **Carga em lote (`seed.py`):** gera 30.000 leads fictícios (Faker) e os insere com `executemany` em uma única transação, em vez de um commit por linha.
* **Índice B-tree em `name`:** criado em `api/database.py`. Em uma medição local (1.000 buscas exatas `name = ?` em 30.000 registros), o tempo caiu de cerca de 1,7 s para cerca de 0,003 s. Os valores absolutos variam por máquina; veja abaixo como reproduzir.

### Limitação conhecida

O índice só acelera busca **exata** pelo nome. A rota `/leads/search` busca o nome com `LIKE '%texto%'`, e o SQLite resolve isso com varredura completa da tabela, mesmo com o índice. Próximo passo possível: busca de texto com FTS5.

## Stack

Python, FastAPI, SQLite, Pydantic, Uvicorn, Faker.

## Como executar

Rode todos os comandos a partir da raiz do projeto.

```bash
git clone https://github.com/Bernarr-77/cadastro_leads.git
cd cadastro_leads

python -m venv venv
# Windows: venv\Scripts\activate
# Linux/Mac: source venv/bin/activate

pip install "fastapi[standard]" "pydantic[email]" pydantic-extra-types phonenumbers faker

python api/database.py     # cria leads.db, a tabela e o índice
python seed.py             # insere 30.000 leads fictícios
fastapi dev api/main.py    # sobe a API
```

Documentação interativa (Swagger): http://localhost:8000/docs

## Reproduzindo a medição do índice

```bash
python teste_velocidade.py    # 1.000 buscas exatas, com índice

# remove o índice e mede de novo:
python -c "import sqlite3; sqlite3.connect('leads.db').execute('DROP INDEX idx_leads_name')"
python teste_velocidade.py

# recria o índice:
python api/database.py
```
