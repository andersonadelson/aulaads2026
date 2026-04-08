# Tutorial Parte 2: Criando a Rota de Cidades e Lidando com Chaves Estrangeiras

Sejam bem-vindos à Parte 2 do nosso desenvolvimento. Agora que já dominamos o CRUD básico na tabela de Estados, daremos o próximo passo lógico em Bancos de Dados Relacionais: criar as operações para a tabela `tb_cidades`.

Por que Cidades? Porque toda cidade no nosso sistema obrigatoriamente pertence a um Estado. Essa dependência cria o que chamamos de Relacionamento e Chave Estrangeira (Foreign Key). Isso nos obrigará a sermos mais inteligentes no framework em Python de modo a evitar que o sistema tente cadastrar uma cidade em um Estado totalmente inexistente.

**Regra de Ouro da Aula:** Tudo a partir daqui é um acréscimo de estudo contínuo. Ou seja, você **não** vai apagar o que já fez guiado no tutorial originário. Você vai apenas adicionar o novo código de Cidades exatamente embaixo do código dos Estados nestes mesmos arquivos de linguagem trabalhados anteriormente!

## Passo 1: Atualizando os Modelos de Banco (models.py)

No mesmo arquivo `models.py`, você precisará importar a ferramenta de Chave Estrangeira protetora do SQLAlchemy na primeira linha e adicionar a nova classe logo abaixo do último código de linhas representando a tabela de cidades.

Vá nas importações (primeira linha) e acrescente `ForeignKey` deste jeito:
```python
from sqlalchemy import Column, Integer, String, ForeignKey
from database import Base
```

Em seguida, vá até a exata última linha do seu arquivo de código atual abaixo da classe Estado e cole:
```python
class Cidade(Base):
    __tablename__ = "tb_cidades"

    cod_cidade = Column(Integer, primary_key=True, index=True)
    nome_cidade = Column(String(100), nullable=False)
    # A linha relacional abaixo avisa o Python que a coluna pertence obrigatoriamente a um Estado
    cod_estado = Column(Integer, ForeignKey("tb_estados.cod_estado"), nullable=False)
```

## Passo 2: Atualizando os Esquemas de Validação (schemas.py)

Vá para o final do seu arquivo de formulário `schemas.py`. Vamos criar a validação rígida de dados programada das cidades em blocos. Perceba visualmente que na hora do usuário final enviar o corpo da requisição (JSON), nós obrigaremos ele a relatar o número de identificador codificado inteiro de ligação do Estado superior.

```python
class CidadeBase(BaseModel):
    nome_cidade: str
    cod_estado: int

class CidadeCreate(CidadeBase):
    pass

class CidadeResponse(CidadeBase):
    cod_cidade: int

    class Config:
        from_attributes = True
```

## Passo 3: Novas Rotas Com Verificação (main.py)

No final absoluto do arquivo mestre `main.py`, vamos construir ativamente e estruturar as quatro funções HTTP voltadas totalmente para a tabela `tb_cidades`.

Lembra do nosso "erro fatal 500" que derrubava e assustava programadores se enviássemos dados incorretos e o banco rejeitasse rudemente? Na rota de criar o registro de Cidade (via POST), nós blindaremos nossa API para se portar de forma hiper inteligente: antes de incomodar severamente o nosso MariaDB jogando a responsabilidade do registro na nova Cidade, a própria subcamada da API fará uma busca independente isolada em milissegundos a fim de confirmar logicamente se aquele número preenchido em `cod_estado` possui um Estado físico cadastrado na respectiva base original ou não!

Cole rigorosamente essas novas rotas completas abaixo após a linha final existente de comando no seu `main.py`:

```python
# ==========================================
# ROTAS DA TABELA CIDADES
# ==========================================

# Rota para Criar Cidade (Regra Forte e Estratégica Inserida)
@app.post("/cidades/", response_model=schemas.CidadeResponse, status_code=201)
def criar_cidade(cidade: schemas.CidadeCreate, db: Session = Depends(get_db)):
    
    # Validação Ativa de Regra Mestre Categórica
    # Ordem: Buscar conferir se o numero de preenchimento relatado bate em algum registro de Estado
    estado_existe = db.query(models.Estado).filter(models.Estado.cod_estado == cidade.cod_estado).first()
    
    # Se bater no banco remoto e retornar em vazio silencioso da busca, barramos o processo e o próprio usuário sem forçar o banco.
    if estado_existe is None:
        raise HTTPException(
            status_code=404, 
            detail="Operação Cancelada: O ID desse Estado inserido não tem registros no banco. Cadastre um Estado correto via POST antes de criar novas Cidades."
        )

    # Continuação natural lógica se a rigorosa checagem superior deu passagem completa
    nova_cidade = models.Cidade(
        nome_cidade=cidade.nome_cidade,
        cod_estado=cidade.cod_estado
    )
    db.add(nova_cidade)
    db.commit()
    db.refresh(nova_cidade)
    return nova_cidade

# Rota para Listar Cidades Amplamente
@app.get("/cidades/", response_model=List[schemas.CidadeResponse])
def listar_cidades(skip: int = 0, limit: int = 100, db: Session = Depends(get_db)):
    lista_cidades = db.query(models.Cidade).offset(skip).limit(limit).all()
    return lista_cidades

# Rota para Buscar Isoladamente Uma Cidade Específica 
@app.get("/cidades/{cod_cidade}", response_model=schemas.CidadeResponse)
def buscar_cidade(cod_cidade: int, db: Session = Depends(get_db)):
    cidade = db.query(models.Cidade).filter(models.Cidade.cod_cidade == cod_cidade).first()
    if cidade is None:
        raise HTTPException(status_code=404, detail="Cidade Inexistente no Banco.")
    return cidade

# Rota de Manutenção e Atualização de Cidades Substitutas
@app.put("/cidades/{cod_cidade}", response_model=schemas.CidadeResponse)
def atualizar_cidade(cod_cidade: int, cidade_nova: schemas.CidadeCreate, db: Session = Depends(get_db)):
    cidade = db.query(models.Cidade).filter(models.Cidade.cod_cidade == cod_cidade).first()
    if cidade is None:
        raise HTTPException(status_code=404, detail="Cidade Não Localizada.")
        
    # Mais checagens obrigatórias relativas a Fantasmas e Alteração Irregular!
    estado_existe = db.query(models.Estado).filter(models.Estado.cod_estado == cidade_nova.cod_estado).first()
    if estado_existe is None:
        raise HTTPException(status_code=404, detail="Operação Irregular Recusada: Novo número de Estado pretendido está sem vínculo válido de cadastramento.")

    cidade.nome_cidade = cidade_nova.nome_cidade
    cidade.cod_estado = cidade_nova.cod_estado
    
    db.commit()
    db.refresh(cidade)
    return cidade

# Rota Varredora para Deletar Cidades
@app.delete("/cidades/{cod_cidade}", status_code=204)
def deletar_cidade(cod_cidade: int, db: Session = Depends(get_db)):
    cidade = db.query(models.Cidade).filter(models.Cidade.cod_cidade == cod_cidade).first()
    if cidade is None:
        raise HTTPException(status_code=404, detail="Cidade Inexistente Restritiva.")
    
    db.delete(cidade)
    db.commit()
    return None
```

## Passo 4 (Prático): Testando o Limite de Trava Relacional via Hoppscotch Real Externo

Agora chegou as atribuições maravilhosas avaliativas nos laboratórios dinâmicos virtuais.

No terminal local na classe, certifique que o clássico servidor Uvicorn encontre-se em repouso de rotina ou operante.
Em cenários manuais de praxe desligue o Uvicorn de rotina com segurança anterior apertando o comando simultâneo em teclado de "CTRL + C" se necessário recarregar em base estática sem plugins, e lance novamente por medida curativa via:
```bash
sudo venv/bin/uvicorn main:app --host 0.0.0.0 --port 80
```

Seu desafio profissional agora engaja utilizar a tela corporativa Hoppscotch afim de submeter a forte malha recém programada Python de validação dupla com Chaves Estrangeiras a severos estresses rigorosos predefinidos por você.

**1. Operando um Teste Limitativo Negativo (Garantia de que Front-ends alheios cometessem falhas de digitação aleatórias nos formulários que dessem prejuízos a nós e a banco):**
Tente fabricadamente simular injetar um método rotineiro e tradicional voltado a inserção em `POST` acessando endereços web formatado para o lab da forma usual: `http://SEU_IP_AWS/cidades/`.
Embutida na importante aba JSON orientada ao `Body`, coloque uma associação voltada ao preenchimento codificado direcionado a ID alheio e gigantesco aleatório fantasiado inexistente em toda tabela do banco inferior.
Exemplo intencionalmente precarizado:
```json
{
  "nome_cidade": "São Paulo Errada",
  "cod_estado": 9999
}
```
**Resultado esperado aos Alunos:** Um recado explícito elegante apontará ao painel sem comprometer estruturas e acusará retorno `404 Not Found` explicitando pontualmente: "Operação Cancelada: O ID desse Estado inserido não tem registros no banco...". Isso demonstra na vida material dos programadores exatamente a competência de prender problemas antecipados nas engrenagens e lógicas codificadas das próprias APIs preservando em contrapartida os bancos gigantes!

**2. Operando Inserções Legitimadas Eficientes (Teste de Sucesso Positivado Realizado):**
Agora acione devidamente as pesquisas prévias rodando método tradicional HTTP em `GET` pontual baseando a procura por intermédio da lista `/estados/`.
Recupere inteligentemente os dados codificados em real validade de ID (Exemplo: Estado referencial de cadastro base número `1` já operante ou em casos equivalentes no banco do seu grupo laboratorial). 
Preencha a formatação e refaça a chamada original POST:
```json
{
  "nome_cidade": "Taubaté",
  "cod_estado": 1
}
```
**Resposta esperada:** Retorno glorioso final autêntico e liberado `201 Created`! Com isso o relacionamento da tabela Cidade na raiz do SQL cruza pontes firmemente validadas ligadas ao Estado pai no Banco e tudo garante em integridade correta sem a menor fratura visualizada de lógicas ou códigos estourados 500 no ar impiedosos!
