# Tutorial: Criando uma API com FastAPI para a Tabela Estados

Nesta aula, vamos construir uma API Restful utilizando o framework FastAPI em Python. Esta API irá se conectar ao nosso banco de dados MariaDB e realizar as operações de CRUD (Criar, Ler, Atualizar, Deletar) na tabela tb_estados.

Também vamos configurar o CORS e lidar com as variáveis de ambiente para garantir a segurança e permitir que outro servidor consuma a nossa API. A API rodará na porta 80, respondendo via protocolo HTTP para respeitar as exigências de rede da escola.

## Passo 1: Preparando o Ambiente

Primeiro, crie uma pasta para o projeto e abra o terminal dentro dela. Vamos criar e ativar um ambiente virtual para isolar e organizar nossas dependências.

Para Windows:
```bash
python -m venv venv
venv\Scripts\activate
```

Para Linux ou macOS:
```bash
python3 -m venv venv
source venv/bin/activate
```

Agora, instale as bibliotecas necessárias executando o comando abaixo:
```bash
pip install fastapi uvicorn sqlalchemy pymysql python-dotenv pydantic
```

## Passo 2: Segurança e Variáveis de Ambiente

Nunca devemos deixar as senhas do banco de dados expostas no código fonte. Para proteger essas informações, vamos usar um arquivo oculto chamado varíaveis de ambiente.
Crie um arquivo chamado exatamente de `.env` na raiz do seu projeto e adicione suas credenciais:

```env
DB_USER=root
DB_PASSWORD=aluno123
DB_HOST=localhost
DB_PORT=3306
DB_NAME=bd_escola
```

Aviso Importante: Se for enviar o projeto para o GitHub ou outra plataforma, não se esqueça de criar um arquivo chamado `.gitignore` e colocar `.env` nele para que sua senha não seja enviada para a internet em repositórios públicos públicos.

## Passo 3: Configuração da Conexão

Vamos criar o primeiro arquivo em Python, chamado `database.py`. Ele será responsável por ler as variáveis de segurança e estabelecer a comunicação com o MariaDB.

```python
import os
from sqlalchemy import create_engine
from sqlalchemy.orm import declarative_base, sessionmaker
from dotenv import load_dotenv

# Carrega as variáveis de segurança na memória do código
load_dotenv()

DB_USER = os.getenv("DB_USER")
DB_PASSWORD = os.getenv("DB_PASSWORD")
DB_HOST = os.getenv("DB_HOST")
DB_PORT = os.getenv("DB_PORT")
DB_NAME = os.getenv("DB_NAME")

# Monta a estrutura da string de URL exigida pelo SQLAlchemy
URL_BANCO = f"mysql+pymysql://{DB_USER}:{DB_PASSWORD}@{DB_HOST}:{DB_PORT}/{DB_NAME}"

engine = create_engine(URL_BANCO)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

# Função que gera uma sessão com o banco de forma protegida e fecha ao final do uso
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

## Passo 4: O Modelo da Tabela

Crie um arquivo chamado `models.py`. O objetivo aqui é ensinar o Python a entender a estrutura da nossa tabela de forma orientada a objetos usando ORM.

```python
from sqlalchemy import Column, Integer, String
from database import Base

class Estado(Base):
    __tablename__ = "tb_estados"

    cod_estado = Column(Integer, primary_key=True, index=True)
    nome_estado = Column(String(50), nullable=False)
    sigla_estado = Column(String(2), nullable=False)
```

## Passo 5: As Regras de Validação de Dados

O framework FastAPI utiliza a biblioteca Pydantic para ter a garantia matemática e de tipagem correta na entrada e saída dos dados. Vamos criar essas regras em no arquivo chamado `schemas.py`.

```python
from pydantic import BaseModel

class EstadoBase(BaseModel):
    nome_estado: str
    sigla_estado: str

class EstadoCreate(EstadoBase):
    pass

class EstadoResponse(EstadoBase):
    cod_estado: int

    class Config:
        from_attributes = True
```

## Passo 6: O Coração da API e Suas Rotas

Chegamos ao ponto principal. Crie o arquivo `main.py`. Este código declara todas as rotas de servidor (endpoints) que manipulam a tabela e configura a trava de segurança chamada CORS.

Dica Escolar (Segurança na VPC): No mercado de trabalho, não deixamos o CORS totalmente aberto na internet. Como o seu outro servidor do front-end está na mesma rede isolada da AWS (mesma VPC), podemos informar uma lista autorizada para que a API só responda aos vizinhos confiáveis. Vamos incluir o IP Privado do outro servidor nesta lista.

```python
from fastapi import FastAPI, Depends, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from sqlalchemy.orm import Session
from typing import List

import models
import schemas
from database import engine, get_db

# Esta linha ajuda a espelhar o modelo no banco, não apaga dados existentes
models.Base.metadata.create_all(bind=engine)

app = FastAPI(title="API Sistema Escolar", description="Operações do banco ds_escola")

# Lista de endereços autorizados a consumir a API de forma segura (Desativada para testes em sala)
# Quando for para o mercado, remova os comentários e utilize a lista abaixo.
# origens_seguras = [
#     "http://10.0.1.50",       # Substitua pelo IP interno do seu outro servidor na mesma VPC
#     "https://meusistema.com", # Exemplo de liberação de um domínio específico em produção
#     "http://localhost",       # Acesso da própria máquina para seus alunos conseguirem testar
#     "http://localhost:8000"   # Porta alternativa em ambiente de aulas práticas
# ]

# Configuração aberta de CORS (Compartilhamento de Recursos de Origem Cruzada)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"], # Permitindo acessos de toda a internet temporariamente
    # allow_origins=origens_seguras, # Linha de segurança para aplicação futura
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Rota para Criar um novo Registro (POST)
@app.post("/estados/", response_model=schemas.EstadoResponse, status_code=201)
def criar_estado(estado: schemas.EstadoCreate, db: Session = Depends(get_db)):
    novo_estado = models.Estado(
        nome_estado=estado.nome_estado,
        sigla_estado=estado.sigla_estado
    )
    db.add(novo_estado)
    db.commit()
    db.refresh(novo_estado)
    return novo_estado

# Rota para Listar todos os Registros (GET)
@app.get("/estados/", response_model=List[schemas.EstadoResponse])
def listar_estados(skip: int = 0, limit: int = 100, db: Session = Depends(get_db)):
    lista = db.query(models.Estado).offset(skip).limit(limit).all()
    return lista

# Rota para Buscar um Registro Específico (GET)
@app.get("/estados/{cod_estado}", response_model=schemas.EstadoResponse)
def buscar_estado(cod_estado: int, db: Session = Depends(get_db)):
    estado = db.query(models.Estado).filter(models.Estado.cod_estado == cod_estado).first()
    if estado is None:
        raise HTTPException(status_code=404, detail="Estado Inexistente.")
    return estado

# Rota para Atualizar um Registro (PUT)
@app.put("/estados/{cod_estado}", response_model=schemas.EstadoResponse)
def atualizar_estado(cod_estado: int, estado_novo: schemas.EstadoCreate, db: Session = Depends(get_db)):
    estado = db.query(models.Estado).filter(models.Estado.cod_estado == cod_estado).first()
    if estado is None:
        raise HTTPException(status_code=404, detail="Estado Inexistente.")
    
    estado.nome_estado = estado_novo.nome_estado
    estado.sigla_estado = estado_novo.sigla_estado
    
    db.commit()
    db.refresh(estado)
    return estado

# Rota para Excluir um Registro (DELETE)
@app.delete("/estados/{cod_estado}", status_code=204)
def deletar_estado(cod_estado: int, db: Session = Depends(get_db)):
    estado = db.query(models.Estado).filter(models.Estado.cod_estado == cod_estado).first()
    if estado is None:
        raise HTTPException(status_code=404, detail="Estado Inexistente.")
    
    db.delete(estado)
    db.commit()
    return None
```

## Passo 7: Como Rodar a Aplicação

Com os arquivos codificados e as variáveis seguras configuradas, podemos colocar a aplicação online. Considerando a infraestrutura de rede da Escola que passa somente pelas portas permitidas (no caso escolhemos HTTP), usaremos a porta 80. A diretriz de IP `0.0.0.0` faz a aplicação aceitar conexões blindadas e seguras vindas externas da rede como de outros servidores em vez de apenas o localhost local.

Dica Escolar (Conflito de Portas): Se o servidor Linux da sala já estiver rodando o Apache (para funcionar o site ou PHPMyAdmin) utilizando essa mesma porta 80, o Uvicorn não conseguirá ocupar a porta e acusará o erro de já estar em uso (`Address already in use`). Pare o serviço do Apache de forma temporária usando este comando:

```bash
sudo systemctl stop httpd
```

Em seguida, no terminal de comandos da instância, inicie de fato a API executando a biblioteca Uvicorn:

```bash
uvicorn main:app --host 0.0.0.0 --port 80
```

Se o ambiente Linux bloquear o uso dessa porta (já que portas baixas exigem permissão Root), será necessário usar `sudo`. Atenção: ao usar `sudo`, o sistema de segurança sai temporariamente do seu ambiente virtual (venv) e ocorre o erro `command not found`. Para corrigir isso, execute informando o caminho exato do painel uvicorn dentro do seu venv:

```bash
sudo venv/bin/uvicorn main:app --host 0.0.0.0 --port 80
```

A API já estará ativada. O ecossistema do FastAPI cria a documentação da arquitetura e especificações de uso de forma dinâmica padrão. Acesse no navegador o link abaixo da internet e verifique:

http://localhost/docs

Observação importante: Modifique o termo `localhost` para o endereço de IP da máquina virtual da AWS ou servidor de hospedagem onde o banco de dados e a respectiva linguagem Python encontram-se atualmente em operação se for necessário.
Por meio dessa tela integrada (Swagger), seus alunos conseguirão exercitar todos os testes da API diretamente no navegador (criar, ler, atualizar e apagar dados), dispensando temporariamente recursos avulsos de software.

## Passo 8 (Avançado): Teste de Integração Real com Hoppscotch

Depois que toda a turma estiver tranquila e dominando os testes básicos usando o `/docs`, chegou o momento didático perfeito para mostrar a eles como o mercado de trabalho consome essa API de fora.

Para uma experiência profissional e realística (simulando que um sistema Front-end de uma empresa está buscando seus dados da tabela), utilizaremos esta excelente ferramenta auxiliar para este propósito:
http://hoppscotch.io/

*(Dica Escola: O aplicativo site Hoppscotch é a melhor alternativa Open Source em comparação com Postman. A principal e enorme vantagem em salas de aula e ensino prático laboratorial é que ele roda na nuvem da internet, logo não pesa a rede da máquina e também não exige de instalações e burocracias com logins dos alunos da Universidade).*

1. Entre na página inicial do site do Hoppscotch mencionado nos passos acima.
2. Na respectiva barra longa de criação de chamadas URL centrais da tela principal, mantenha selecionado o método padrão `GET`.
3. Cole a respectiva URL completa com o devido caminho da máquina atual em que a aplicação do FastAPI encontra-se rodando hospedada (Exemplo laboratorial referencial: `http://MEU_IP_DA_AWS/estados/`).
4. Execute confirmando no botão de Enviar (Botão cor verde chamado "Send").

Na seção da direita final, os dados virão na cor formato JSON do BD_Escola nativo de MariaDB da rede de alunos. Esta etapa finalmente mostra aos Universitários a efetividade da segurança imposta e o desbloqueio permitido pelo CORS construído por vocês!

### Bônus: Inserindo Dados com o Método POST no Hoppscotch

Para testar o cadastro real de um novo Estado, nós precisamos enviar as informações para o servidor através daquilo que chamamos de "corpo da requisição" (Body). O processo no Hoppscotch fica assim:

1. Naquela mesma barra principal superior, mude a caixa de método de `GET` para **`POST`**.
2. Logo abaixo da barra de inserção de URL, clique com o mouse na aba chamada **"Body"** (Corpo).
3. Selecione a opção chamada **"application/json"** (A linguagem universal de comunicação de APIs no mercado).
4. Uma caixa de texto de código vai aparecer. Nela, digite de forma rigorosa as informações daquele novo registro de Estado exatamente como foi mapeado por nós e exigido pelo nosso arquivo de regras lógicas do Python (`schemas.py`):

```json
{
  "nome_estado": "Amazonas",
  "sigla_estado": "AM"
}
```

5. Clique novamente no clássico botão verde **"Send"**.

Você verá instantaneamente na interface de resposta do lado direito a mensagem de sucesso de servidor correspondente ao código HTTP `201 Created` e os respectivos dados do Estado Amazonas retornando, sendo que desta vez ele virá acompanhado pelo seu próprio número identificador único `cod_estado` cujo banco MariaDB auto incrementou e acabou de gerar sozinho com total sucesso!

### Bônus 2: Consultando, Atualizando (PUT) e Apagando (DELETE)

**1. Buscar apenas um estado (GET Específico):**
Se quisermos consultar no banco apenas o estado que acabamos de criar (vamos supor que o MariaDB deu o ID número `7` para o Amazonas), a regra é:
* **Método selecionado:** `GET`
* **Sua nova URL:** Coloque a barra e o ID no final do endereço (Exemplo: `http://MEU_IP_DA_AWS/estados/7`)
* Deixe a aba "Body" totalmente vazia de lado para leituras simples.
* Quando apertar em "Send", o sistema retornará em forma visual JSON unicamente os dados ligados àquela chave primária exata.

**2. Alterando Dados (Método PUT):**
Imagine que a sigla de fato ficou errada. Usamos sempre o PUT passando qual identificador mexeremos e o novo dado substituto:
* **Método selecionado:** `PUT`
* **Sua nova URL:** Idêntica à URL de cima, determinando quem atualizar: `http://MEU_IP_DA_AWS/estados/7`
* **Aba Body:** Ative novamente a função "application/json" e cole as informações atualizadas abaixo:
```json
{
  "nome_estado": "Amazonas Alterado",
  "sigla_estado": "AZ"
}
```
* Ao acionar "Send", o MariaDB receberá as especificações via rota Python e fará uma sobreposição de update na mesma hora.

**3. Apagando e Varrendo (Método DELETE):**
A operação final para deletar da base o estado recém-criado:
* **Método selecionado:** `DELETE`
* **Sua nova URL:** O mesmo endereço determinista possuindo a numeração única na ponta: `http://MEU_IP_DA_AWS/estados/7`
* **Atenção:** Como estamos ordenando que os sistemas não leiam nem atualizem, métodos DELETE de servidor não precisam e nem utilizam de envio de nenhuma palavra no Body, a exigência de inteligência se retém apenas ao ID contido no final da chamada de internet.
* Acione "Send". Note curiosamente que o painel mostrará a mensagem de rede `204 No Content`. Para todos nós, significa **deu certo**. O servidor cumpriu a função de apagar e "não enviou nenhum tipo conteúdo de retorno de tela" porque todo seu dado não existe mais na tabela de máquina.
