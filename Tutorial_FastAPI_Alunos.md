# Tutorial Parte 3: Tabela Alunos, Tipos Opcionais e Exclusao Logica (Soft Delete)

Excelente avanço! Chegamos à terceira etapa da nossa jornada de desenvolvimento de APIs com o FastAPI. Agora vamos mapear a tabela `tb_alunos`.

A tabela de alunos traz desafios fantásticos e extremamente comuns no mundo real da programação:
1. Trabalhar com datas (`data_cadastro_aluno`).
2. Trabalhar com campos não obrigatórios ou nulos (`email_aluno` e `idade_aluno` possuem a regra estrutural vazia `DEFAULT NULL`).
3. O principal pilar corporativo: A Exclusão Lógica. Em grandes empresas nós não varremos clientes ou alunos do banco de dados (Hard Delete), nós apenas mudamos o status deles para inativo (`ativo_aluno` igual a zero ou falso).

Siga os passos abaixo, colando este código sempre no final de cada respectivo arquivo, assim como fizemos nas aulas passadas.

## Passo 1: Atualizando Modelos de Banco (models.py)

Vá na primeira linha do seu `models.py` e traga as ferramentas poderosas do SQLAlchemy focadas em tempo e checagem binária (Boolean e Date).

Altere os seus primeiros códigos fixos do arquivo de banco inserindo os dois últimos termos textuais `Boolean` e `Date`:
```python
from sqlalchemy import Column, Integer, String, ForeignKey, Boolean, Date
from database import Base
```

Agora, desça até a última linha deste mesmo arquivo (logo depois da classe Cidade) e insira o código em Python mimetizando a vasta tabela formadora de alunos. Note o uso cuidadoso e específico das chaves `nullable=True` permitindo buracos ou vazios previstos nas diretrizes obrigatórias nulas do MariaDB.

```python
class Aluno(Base):
    __tablename__ = "tb_alunos"

    cod_aluno = Column(Integer, primary_key=True, index=True)
    nome_aluno = Column(String(100), nullable=False)
    email_aluno = Column(String(100), nullable=True) # Pode ser deixado em branco
    idade_aluno = Column(Integer, nullable=True)     # Pode ser deixado em branco
    cod_cidade = Column(Integer, ForeignKey("tb_cidades.cod_cidade"), nullable=False)
    data_cadastro_aluno = Column(Date, nullable=False)
    ativo_aluno = Column(Boolean, nullable=False, default=True) # Começa sempre ativado (1)
```

## Passo 2: O Esquema Flexível de Entrada (schemas.py)

Como agora temos campos que podem ser brancos vazios ou inexistentes sem problemas punitivos de tela, vamos buscar o kit de ferramentas `Optional` da linguagem crua do núcleo base do Python e a validadora nativa global standard utilitária em calendário `datetime` de base formal de tempo.

Na parte de cima rígida (topo) do seu arquivo `schemas.py`:
```python
from pydantic import BaseModel
from typing import Optional
from datetime import date
```

Agora, vá no fim total da lista de Cidades existente e estabeleça de fato o Pydantic focado aos alunos avaliativos:

```python
class AlunoBase(BaseModel):
    nome_aluno: str
    email_aluno: Optional[str] = None
    idade_aluno: Optional[int] = None
    cod_cidade: int
    data_cadastro_aluno: date
    ativo_aluno: bool = True

class AlunoCreate(AlunoBase):
    pass

class AlunoResponse(AlunoBase):
    cod_aluno: int

    class Config:
        from_attributes = True
```

## Passo 3: Rotas Corporativas Inteligentes (main.py)

Abra e acione seu arquivo superior rotacional principal `main.py`. Vá até a base extrema final do projeto estrutural Python lá configurado. 
Note rigidamente que alteramos propositalmente a matemática mecânica de exclusão do arquivo no Método DELETE. Trocaremos a perigosa destruição cega destrutiva varredoura da memória para uma mudança branda baseada apenas em inversão visual técnica para Falso no modelo lógico do banco!

```python
# ==========================================
# ROTAS DA TABELA ALUNOS
# ==========================================

# Rota para Matricular Novo Aluno
@app.post("/alunos/", response_model=schemas.AlunoResponse, status_code=201)
def criar_aluno(aluno: schemas.AlunoCreate, db: Session = Depends(get_db)):
    
    # Conferência protetora primária ligando o código cidade
    cidade_existe = db.query(models.Cidade).filter(models.Cidade.cod_cidade == aluno.cod_cidade).first()
    
    if cidade_existe is None:
        raise HTTPException(status_code=404, detail="Matrícula Negada: A cidade relatada não tem código numérico referenciado criado na base.")

    novo_aluno = models.Aluno(**aluno.model_dump())
    db.add(novo_aluno)
    db.commit()
    db.refresh(novo_aluno)
    return novo_aluno

# Rota de Chamada e Listagem Pública de Alunos
@app.get("/alunos/", response_model=List[schemas.AlunoResponse])
def listar_alunos(skip: int = 0, limit: int = 100, db: Session = Depends(get_db)):
    # Desafio proposto e resolvido: Buscar e entregar visualmente apenas alunos ativos lógicos (True)!
    lista_alunos = db.query(models.Aluno).filter(models.Aluno.ativo_aluno == True).offset(skip).limit(limit).all()
    return lista_alunos

# Atualizar Dados Cadastrais do Aluno
@app.put("/alunos/{cod_aluno}", response_model=schemas.AlunoResponse)
def atualizar_aluno(cod_aluno: int, aluno_novo: schemas.AlunoCreate, db: Session = Depends(get_db)):
    aluno = db.query(models.Aluno).filter(models.Aluno.cod_aluno == cod_aluno).first()
    if aluno is None:
        raise HTTPException(status_code=404, detail="Perfil Estudantil não registrado e nunca encontrado.")
        
    cidade_existe = db.query(models.Cidade).filter(models.Cidade.cod_cidade == aluno_novo.cod_cidade).first()
    if cidade_existe is None:
        raise HTTPException(status_code=404, detail="Alteração Categórica Recusada: Número referencial de cidade errôneo de preenchimento.")

    aluno.nome_aluno = aluno_novo.nome_aluno
    aluno.email_aluno = aluno_novo.email_aluno
    aluno.idade_aluno = aluno_novo.idade_aluno
    aluno.cod_cidade = aluno_novo.cod_cidade
    aluno.data_cadastro_aluno = aluno_novo.data_cadastro_aluno
    aluno.ativo_aluno = aluno_novo.ativo_aluno
    
    db.commit()
    db.refresh(aluno)
    return aluno

# Rota Famosa de Exclusão Lógica e Soft Delete (Truque de Mercado)
@app.delete("/alunos/{cod_aluno}")
def exclusao_corporativa_aluno(cod_aluno: int, db: Session = Depends(get_db)):
    aluno = db.query(models.Aluno).filter(models.Aluno.cod_aluno == cod_aluno).first()
    if aluno is None:
        raise HTTPException(status_code=404, detail="Aluno Alvo inexistente na rede acadêmica consultada.")
    
    # No lugar da remoção forçada permanente do Python na máquina de SQL, realizamos o bloqueio de Status binário!
    aluno.ativo_aluno = False
    db.commit()
    
    return {"informativo_padrao": "O aluno selecionado foi inativado fisicamente com excelente progresso logado no banco relacional MariaDB seguro."}
```

## Passo 4: Operando Laboratórios Restritos (Hoppscotch de Rotina Prática)

Este projeto garante habilidades excepcionais para um programador estagiário júnior visando entrar no mercado de tecnologia em breve. Após recarregar em linha tradicional seu Uvicorn nativo reiniciado do terminal laboratorial:

Consuma suas plataformas de testes visuais Hoppscotch!

**1. Cadastrando e Despistando Limitações Absolutas em API Flexível:**
Muitas aplicações proíbem inserções não plenas em envio restrito de JSON visual (Body vazio cego falho e de negação 422 Unprocessable Entity padrão estrutural). Seu banco base de classes contudo lida bravamente contendo colunas em campos nulos vazios nativos programados. Teste e prove para seus orientandos o poder real construtivo fazendo submissão intencional num `POST` de sucesso garantido contendo somente aquilo limitadamente absoluto de preenchimento vital obrigatório de classe:

```json
{
  "nome_aluno": "João das Dúvidas Vazias",
  "cod_cidade": 1,
  "data_cadastro_aluno": "2026-03-31",
  "ativo_aluno": true
}
```
Como nós programamos ativamente para furos de falta opcionais (exemplo em email vazio e ausência inteira numeral de idade orgânica), o servidor e sistema em Python deve inteligentemente completar os vazios perfeitamente submetendo dados com campo natural Nulo perfeitamente lógicado no motor MariaDB sem derrubar nada e subindo a tela rotineira em cor verde para vitória visual laboratorial `201 Created`!

**2. A Exclusão Elegante Lógica:**
Mande a URL padrão final de terminal para o método DELETE clássico apontando o número desse cadastro formatado nas regras anteriores (Exemplo numérico rotineiro: `/alunos/1`). 

Ao realizar confirmação vital da requisição virtual via Hoppscotch, o estudante acadêmico notará algo imensamente transformador de visão limitante analítica da velha escola teórica relacional direta:
No lugar cruel da temida obliteração varredoura restrita, sua tela apontará e exibirá com clareza devolvendo o JSON corporativo formal formatado e legível programado pelo FastAPI: *"O aluno selecionado foi inativado fisicamente..."*. Tendo ele permanecido fisicamente arquivado gravado no banco estruturado blindado de dados mestre real para auditoria analítica e checagem, mas jamais brotando livre em visualizações na tela clássica unificada do método nativo GET geral final codificado de listagens acima em passo anterior!
