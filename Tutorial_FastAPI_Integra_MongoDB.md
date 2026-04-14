# Tutorial Parte 6: A Magia da Persistência Poliglota (MongoDB + FastAPI)

Sejam bem-vindos ao ápice arquitetural do nosso sistema: a **Persistência Poliglota**. Num cenário real de empresas maduras, dados engessados rigorosos (como matrículas e e-mails) moram seguros em bancos relacionais duros (como o nosso MariaDB). Porém, ferramentas ágeis, fluídas e mutáveis, como **murais de recados, fóruns e logs de atividades**, são designadas aos bancos orientados a documentos NoSQL.

Hoje, provaremos aos alunos que as duas tecnologias, outrora tidas como rivais, podem rodar como irmãs debaixo da mesma API! Criaremos a super flexível coleção de **Mural de Recados**.

## Passo 1: Plugar a Agulha no Banco (database.py)

Até agora, seu arquivo `database.py` operou apenas usando o ecossistema `sqlalchemy` (motor Relacional). Vá para a parte debaixo desse código e insira isoladamente o motor independente de acesso nativo Pymongo declarando o seu `27017` padronizado.

Adicione essas chaves importativas ao final total do documento e crie a ponte isolada:

```python
# ==========================================
# CONEXÕES FLEXÍVEIS: MONGODB (NoSQL)
# ==========================================
from pymongo import MongoClient

# URL universal padrão do MongoDB local na AWS (Porta 27017)
URL_MONGO = "mongodb://localhost:27017/"

# Cria cliente único espelhado que servirá requisições sem "SessionMaker" de SQL pesados
mongo_client = MongoClient(URL_MONGO)

# Ao acessar, se não existir e não conter as coleções prévias, ele autoconstroi magicamente as gavetas base "bd_escola_nosql"
db_nosql = mongo_client["bd_escola_nosql"]
colecao_recados = db_nosql["mural_recados"]
```

## Passo 2: O Esquema Fluído de JSON (schemas.py)

Vá na extremidade final do modelo Pydantic no `schemas.py`. O poderoso do Mongo é a recepção de vetores e campos dinâmicos múltiplos estruturais como "Listas". Note como o campo atrativo `tags` abaixo exige receber uma simples matriz virtual (Array) sem chaves estrangeiras ou outras burocracias de relação complicadas! E sem o fardo relacional obrigando "cod_aluno" travando formulário rígido impeditivo.

*(Atenção: Garanta que você já tenha o `from typing import List` no topo do arquivo)*

```python
class RecadoBase(BaseModel):
    autor: str
    mensagem: str
    tags: List[str] = [] # Exemplo de array de strings
    alerta_urgente: bool = False

class RecadoCreate(RecadoBase):
    pass
    
# Não criaremos um Response espelhado complexo porque o _id original do MongoDB exige manipulações próprias extensas complexas no formato BSON que poluiriam demais aulas básicas. Para o retorno dinâmico ágil, usaremos entrega formatada serializada simples.
```

## Passo 3: Rotas Independentes (main.py)

Nas ultimas rotas englobantes formadoras ativas em seu `main.py`, nós criaremos caminhos para essa nova frente operadora. Iremos importar o que restou de base da `database` construída isoladamente e não chamaremos o impeditivo e travante `Depends(get_db)`. Por se tratar de um motor ágil que atua nativo com dicionários brutos formatados, enviaremos apenas lógicas de base.

Cole este trecho final no seu `main.py`:

```python
# ==========================================
# MURAL DE RECADOS: INTEGRAÇÃO MONGODB NOSQL
# ==========================================

from database import colecao_recados

# Rota Limpa Fabril de Recados (Note que DB não possui Depends relacional SQL limitador)
@app.post("/recados-mongodb/", status_code=201)
def postar_recado_mural(recado: schemas.RecadoCreate):
    
    # O Pydantic nos entrega um dicionário lindo pronto para o motor nativo Mongo absorver orgânico.
    documento_novo_json_limpo = recado.model_dump()
    
    # Inserção Ativa Cega e Livre de Tabelas Prontas
    resultado_operacao = colecao_recados.insert_one(documento_novo_json_limpo)
    
    # Recupera formato seguro em BSON nativo criado via _id do MongoDB para entregar feedback visual na máquina.
    return {
        "status_glorioso": "Recado lançado vivo na Coleção Mural!",
        "mongodb_id_unico": str(resultado_operacao.inserted_id)
    }

# Rota de Chamada Consultiva Ágil BSON
@app.get("/recados-mongodb/")
def ler_todos_os_recados():
    # Coletamos o cursor dinâmico iterável e transformamos ele numa grossa e bruta lista global do servidor
    arquivos_soltos_na_rede = list(colecao_recados.find({}))
    
    # Truque Senion: O formato originário nativo autoral MongoDB Object_id falha em parsing direto de bibliotecas rasas. Precisamos isolar inteligentemente os _ids convertendo-os em string pura para a tela do Front-end renderizar formatados legivelmente o JSON com maestria:
    for arquivo_solto in arquivos_soltos_na_rede:
        arquivo_solto["_id"] = str(arquivo_solto["_id"])
        
    return arquivos_soltos_na_rede
```

## Passo 4: Operando Laboratórios Restritos (Prática no Hoppscotch)

Feche toda a maravilhosa base acadêmica demonstrando o pleno milagre dessa persistência múltipla num caso tático real na classe de testes práticos usando a conhecida ferramenta unificadora. Após acionar o clássico recarregamento virtual terminal no servidor via `uvicorn`:

**1. Criação Dinâmica e Fluída (Enviando o Recado):**
- Configure uma chamada `POST` eaponte para a rota da API focada: `http://SEU_IP_AWS/recados-mongodb/`
- Vá na poderosa aba `"Body"` formatativa e gere e preencha livremente este JSON brincando formalmente ativamente ensinando o fabuloso uso nativo matriz com Listas (`[]`):

```json
{
  "autor": "Coordenador de TI",
  "mensagem": "Todos os servidores de laboratório de ADS passarão por forte reinicialização global formidável na AWS nesta sexta feira devido a integrações finais e expansão do MongoDB formatados no ecossistema Python nativo. Por favor loguem os códigos estáticos das APIs rotineiramente na IDE online logada rotativa.",
  "tags": ["Importante", "Infraestrutura", "Alerta Sexta-Feira"],
  "alerta_urgente": true
}
```

Ao confirmar e engatilhar em "Send", não ocorrerá as terríveis travas de Foreign Keys nem lentidão do SQL nativo. O seu banco Mongo pegou essa arquitetura e injetou dinamicamente um documento BSON! Retornando gloriosamente o formato orgânico de vitória isolado do FastAPI: `"mongodb_id_unico": "6423a2b7e12..."`.

**2. Listagem Orgânica Prática Bruta Final (Testando Leitura BSON):**
- Traga a aba de método nativa de laboratório devolta para `GET` (Sem Payload / Body).
- Envie um "Send" direto puro na mesmíssima exata URL `http://SEU_IP_AWS/recados-mongodb/`.
- Assista e verifique estasiado os alunos reagirem a tela de visualização desdobrando a enorme formidável List de múltiplos Arrays dinâmicos com seus recados salvos permanentemente pelo MongoDB sem NENHUMA amarração estritiva da nossa arquitetura SQLAlchemy anterior!


