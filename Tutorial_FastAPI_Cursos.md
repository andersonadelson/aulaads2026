# Tutorial Parte 4: Tabela Cursos e Casas Decimais (Valores Monetários)

Continuando a nossa jornada de domínio contínuo sobre o universo das aplicações do FastAPI atreladas ao poderoso MariaDB no AWS Linux! Chegou exatamente o ponto laboratorial para lidarmos de fato com a construção orientada da tabela autônoma `tb_cursos`.

A fantástica novidade conceitual neste tutorial base será o tratativo prático de campo monetário estruturado que opera em divisão de casas decimais exatas. Trabalhar lógicas cruas de Back-end com colunas como a `preco_curso` (salva nativamente por nós no MySQL de origem usando padrão engessado e seguro de controle contábil `DECIMAL(10,2)`) exigirá conhecimento e nivelamento das bibliotecas financeiras do Python no arquivo e dos modelos operantes na blindagem JSON vinda pelo Pydantic de ponta a ponta.

Você fixará atenção no padrão corporativo internacional na inserção de decimais em laboratório.

## Passo 1: Atualizando Modelos Extensos Limitantes Numéricos (models.py)

No mesmo arquivo em andamento constante `models.py`, você solicitará obrigatoriamente e importará pontualmente ao topo em sua cabine de importações nativas o método limitador do SQLAlchemy qualificado formalmente sob título de `Numeric`. Adicione a grafia protetora bem ao lado inicial da clássica e primária `Integer`:

```python
from sqlalchemy import Column, Integer, String, ForeignKey, Boolean, Date, Numeric
from database import Base
```

Ao final absoluto de código de programação do modelador visual (abaixo da área logada de encerramento do esquema Estudantil de origem em passo passado), adicione isoladamente com destaque os dados correspondendo obrigatoriamente e explicitos as dez centenas de marca e dois cortes exatos restritos de sua construção SQL base.

```python
class Curso(Base):
    __tablename__ = "tb_cursos"

    cod_curso = Column(Integer, primary_key=True, index=True)
    nome_curso = Column(String(100), nullable=False)
    carga_horaria_curso = Column(Integer, nullable=False)
    preco_curso = Column(Numeric(10,2), nullable=False) # Lida fortemente com controle em limites contábeis em centavos fixos
```

## Passo 2: A Matemática Formativa em Tela (schemas.py)

Vá logo em fim da aba estruturada de arquivos em `schemas.py`.
Na linguagem matriz base orgânica nativa em Python e respectiva estrutura crua do Pydantic para APIs, mapear retornos matemáticos cortados que envolvam divisão com pontuação precisão isoladamente em JSON exige tipificação direta declarando na visualização universal a variante modelo `float` (estrutura de registro em ponto decimal flutuante).

Passe visual e diretamente essas novas checagens rigorosas que blindam a conversão limpa e precisa formativa no ar:

```python
class CursoBase(BaseModel):
    nome_curso: str
    carga_horaria_curso: int
    preco_curso: float

class CursoCreate(CursoBase):
    pass

class CursoResponse(CursoBase):
    cod_curso: int

    class Config:
        from_attributes = True
```

## Passo 3: Operantes Básicas Estabilizadoras Livres (main.py)

Diferenciada estruturalmente de preenchimentos ligados em complexas restrições encadeadas das tabelas vizinhas Alunos/Cidades atreladas sob dependências ativas baseadas em Chaves Estrangeiras limitadoras de salvamento rigorosas, os referidos quadros educacionais contábeis da entidade Cursos seguem uma raiz estática matricial solta da mesma livre formatação simplificada independente inicial construída há longos dias operando originários fluxos do modelo básico em Estados de laboratório! Isto servirá ao estagiário garantindo excelente assimilação de estabilização simples por ausência temporária de Foreign Key de impedimento na rota.

Adicione visual e ordenado sem medos essas chaves construtivas CRUD no fim totalizado formador do código Python originado no seu `main.py` de aula:

```python
# ==========================================
# ROTAS DA TABELA CURSOS (Livre de Restrição Estrangeira)
# ==========================================

# Rota Autônoma Base para Lançamento
@app.post("/cursos/", response_model=schemas.CursoResponse, status_code=201)
def criar_curso(curso: schemas.CursoCreate, db: Session = Depends(get_db)):
    novo_curso = models.Curso(**curso.model_dump())
    db.add(novo_curso)
    db.commit()
    db.refresh(novo_curso)
    return novo_curso

# Listagem Universal Genérica Baseada na Ilimitada Tela
@app.get("/cursos/", response_model=List[schemas.CursoResponse])
def listar_cursos(skip: int = 0, limit: int = 100, db: Session = Depends(get_db)):
    lista = db.query(models.Curso).offset(skip).limit(limit).all()
    return lista

# Seleção Específica Curricular Baseada Unicamente Pelo Sistema Relacional Fixo ID Numérico Restrito
@app.get("/cursos/{cod_curso}", response_model=schemas.CursoResponse)
def buscar_curso(cod_curso: int, db: Session = Depends(get_db)):
    curso = db.query(models.Curso).filter(models.Curso.cod_curso == cod_curso).first()
    if curso is None:
        raise HTTPException(status_code=404, detail="Matriz Restringida Erro: Grade curricular codificada inatingível publicamente e inexistente fisicamente operante em bancos.")
    return curso

# Alinhamento Base e Substituição Cadastral Em Fluxo
@app.put("/cursos/{cod_curso}", response_model=schemas.CursoResponse)
def atualizar_curso(cod_curso: int, curso_novo: schemas.CursoCreate, db: Session = Depends(get_db)):
    curso = db.query(models.Curso).filter(models.Curso.cod_curso == cod_curso).first()
    if curso is None:
        raise HTTPException(status_code=404, detail="Manutenção Recusada em Parede Bloqueada: Referência central educacional pretendida encontra-se inatingível e não mapeada localmente.")

    curso.nome_curso = curso_novo.nome_curso
    curso.carga_horaria_curso = curso_novo.carga_horaria_curso
    curso.preco_curso = curso_novo.preco_curso

    db.commit()
    db.refresh(curso)
    return curso

# Extinção Direta Exclusivamente Plena Desvinculada de Cursos Descontinuados da Matriz Unida Prática
@app.delete("/cursos/{cod_curso}", status_code=204)
def deletar_curso(cod_curso: int, db: Session = Depends(get_db)):
    curso = db.query(models.Curso).filter(models.Curso.cod_curso == cod_curso).first()
    if curso is None:
        raise HTTPException(status_code=404, detail="Operação Restrita Varredora Negada Plenamente: Nenhum objeto de sistema condizente em código real rastreável isoladamente.")

    db.delete(curso)
    db.commit()
    return None
```

## Passo 4: Alerta Corporativo Contábil Aplicado nos Laboratórios Front-End Virtuais Restritivos Limitados Operantes

Apenas acesse rigorosa base laboratorial testando explicitamente este bloqueador clássico padrão das diretrizes ocidentais lógicas ativando normalmente em rota `GET` contínua listando registros ou fabricando inestimável valioso registro na plataforma Hoppscotch em método `POST` acessando: `http://SEU_IP_AWS/cursos/`.

Monte minuciosamente prestando imensurável exata percepção de uso do seu Body sob chave restritiva base `application/json` e crie em código visual esta nova formatação base financeira:

```json
{
  "nome_curso": "Desenvolvimento Rápido em Cloud AWS 2026",
  "carga_horaria_curso": 90,
  "preco_curso": 1950.99
}
```

**Esclarecimento Base da Cultura Prática Tecnológica Vital:**
A exata estrutura numeral flutuante base `1950.99` utiliza sempre ponto com caracter base absoluto contável visual de "Ponto Final" (`.`) efetuando exato papel separatório contábil divisor de casas limpas centesimais!

Sálve de praxe informar ativamente que este é o rigor corporativo universal de APIs formatadas no globo: as matrizes submissas nativas ligadas do MariaDB operando originários motores em Amazon Linux e da biblioteca validadora padrão mundial do Pydantic rechaçam duramente processar números se inseridos pela notação tradicional escolar regional com uso rotineiro da literal e conhecida Vírgula gráfica de leitura (A simulação com preenchimento errôneo exemplificada pontuada como `1950,99`). Enviar "vírgulas imperfeitas" dentro da matriz formativa engendra fatal recusa base imediata rotineira falhando `Parse` e gerando fatalmente um violento `422 Unprocessable Entity` nos computadores estáticos originários das instâncias formatadas alheias não geradoras das exatas linguagens e pontes operantes globais reais absolutas!

Realizada assim e testada sua chamada, logo brotará no sistema final laboratorial limitante externo autônomo as bases verdes formatadas construtivas no glorioso `201 Created`!
