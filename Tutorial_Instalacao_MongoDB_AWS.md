# Tutorial Extra: Instalação e Configuração Clássica do MongoDB no Amazon Linux 2023 (AWS)

Bem-vindo à preparação para o mundo NoSQL! No mercado real, ambientes de nuvem maduros adotam tanto um banco de dados Relacional poderoso e consolidado (MariaDB) quanto um banco de dados ágil Orientado a Documentos (MongoDB) correndo paralelamente. 
Neste braço adicional prático, instalaremos o gigante **MongoDB (versão 7.0+)** no mesmo exato servidor EC2 (Amazon Linux 2023) da AWS que os alunos iniciaram.

Diferente do MariaDB que já possuía pacotes embutidos no sistema operacional (`dnf` natural do AL2023), o MongoDB, por pertencer legalmente a outra empresa centralizadora corporativa de tecnologia, exige que ensinemos o Linux a achar o seu "Repositório Mestre".

Siga precisamente os passos técnicos abaixo no terminal da sua máquina (pode ser aquela mesma janela onde vocês rodaram inicialmente o Uvicorn, basta parar a API temporariamente com `CTRL+C`).

## Passo 1: Informando o Endereço Mestre do MongoDB ao Amazon Linux

O Amazon Linux 2023 usa o gerenciador de pacotes `dnf`. Nós precisamos criar um arquivo de mapa de endereços (conhecido mundialmente como `.repo`) para dizer ao ecossistema da máquina onde baixar o software oficial seguro.

Copie e cole rigorosamente este enorme bloco de código unificado inteiro de uma vez só no terminal e pressione `Enter`:

```bash
cat <<EOF | sudo tee /etc/yum.repos.d/mongodb-org-7.0.repo
[mongodb-org-7.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/amazon/2023/mongodb-org/7.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-7.0.asc
EOF
```
*O comando acima usou privilégios do painel root (sudo) para escrever formalmente e autenticar as credenciais do servidor da MongoDB na sua máquina nua.*

## Passo 2: O Download e Instalação Corporativa

Com o mapa salvo, agora basta dar a clássica e reconhecida ordem formativa no Linux de instalar o pacote mestre global chamado orgânico `mongodb-org`. O `-y` confirma silenciosamente "yes" nas perguntas.

```bash
sudo dnf install -y mongodb-org
```
*Esse processo dura cerca de dois minutos.*

## Passo 3: Ativação, Início Formal e Relargada Inicial

Semelhante ao MariaDB anterior, o Linux apenas instala os fios dos softwares pesados, ele não liga na tomada automático por praxe para economizar recursos. Nós subiremos o recém chegado ecossistema NoSQL ordenando:

**Para iniciar o serviço ativamente e engatá-lo no momento atual:**
```bash
sudo systemctl start mongod
```

**Para gravar na base do SO que ele deve ligar eternamente sozinho caso a máquina inteira AWS seja desligada (Boot automático):**
```bash
sudo systemctl enable mongod
```

**Verifique ativamente a saúde do coração verde do novo motor (Veja o "active (running)"):**
```bash
sudo systemctl status mongod
```
*(Para sair da tela extensa descritiva do status caso ele trave a digitação do painel aperte ativamente a tecla mágica universal `q`).*

## Passo 4: O "MongoDB Shell" (Substituto Moderno do PHPMyAdmin Livre)

O universo NoSQL detém lógicas fascinantes em relação ao SQL que a turma de ADS aprendeu antes.
Se você quiser plugar e ver o MongoDB agindo e digerindo dados puros agora:

Digite no terminal da máquina nua (pode ser como Root ou usuário limpo `ec2-user` base) para entrar maravilhosamente painel na base:
```bash
mongosh
```
E você ganhará acesso corporativo amplo ao terminal interno autônomo daquele motor em JS de MongoDB (O terminal dele começa explicitamente com um sinal rotineiro visual de `test>`).

### Brincadeira Dinâmica Laboratorial Expressa 
Duvida do poder volátil livre orgânico de documentos JSON do Mongo perante as travas das regras em Colunas engessadas absolutas formativas do SQL puro em MariaDB? Mostre isto em formato live code para os graduandos e alunos agora!

Neste terminal novo logado visual do `mongosh`, execute as chaves formativas:
```javascript
use bd_escola_nosql
```
*Isso diz inteligentemente ele trocar de banco. Detalhe revolucionário a se ensinar imediatamente as turmas espantadas: Você e os alunos não precisam jamais enviar métodos base `CREATE DATABASE` nativos burocráticos nele para a base existir previamente antes.*

Crie nativamente e dinamicamente uma coleção voadora (sem criar tabelas!) baseada na aba recados e logs que citei no futuro sistema da escola:
```javascript
db.mural_recados.insertOne({ autor: "Profesor", aviso: "Amanhã não haverá aula!", data: new Date() })
```
*Detalhe visual espetacular dois: a Coleção (Tabela orientada chamada de "mural_recados") nasceu autônoma orgânica junto com o primeiro documento fluido no exato momento que inserimos flexíveis dados de rotina. Ninguém fez `CREATE TABLE`!*

Para trazer visualmente aquele recado de base à tela, aplique em seu sistema prático nativo:
```javascript
db.mural_recados.find()
```
*Isso equivale estritamente as amarras famosas de formatação em `SELECT * FROM tb_mural_recados`, visualizando aquele grandioso objeto autônomo BSON e JS completo fabricado!*

Para sair elegantemente finalizando da tela preta orgânica virtual do Mongo Shell JS e voltar ao console limpo unificado padrão clássico Linux EC2 dos terminais operantes, o aluno só precisa realizar a submissão de código padrão final:
```javascript
exit
```

## Passo 5: Preparando o Ecossistema do Python FastAPI para o Mundo NoSQL

Nas próximas aulas integrativas base formadoras globais de APIs dinâmicas múltiplas unindo Relacional a não Relacional com `uvicorn`, certifique e ordene explicitamente rigorosamente aos acadêmicos que ativem a venv restrita do laboratório antes e baixem a biblioteca grandiosa Pymongo:

```bash
# Na pasta da escola e com a venv ATIVADA ativamente formatada:
pip install pymongo
```

Tudo formatado nativamente, submisso orgânico, pronto, e livre ativamente rotineiro unificadamente rodando liso na porta local paralela universal sem restritivos oficiais de `27017` aguardando as novas grandiosas APIs do FastAPI do próximo e extenso módulo dos cursos plenos!
