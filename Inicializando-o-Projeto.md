# Como inicializar o projeto
## Configuração dos Banco de dados
### Mysql
1. [Instale o Mysql no seu ambiente](https://pt.wikihow.com/Instalar-o-Servidor-de-Banco-de-Dados-MySQL-em-seu-PC-com-Windows)

2. Acesse o MySql pelo terminal ou usando o [Workbench](https://www.mysql.com/products/workbench/)

3. crie o Database ValidacaoPesquiaDjango

### Mongodb
1. Após ter baixado e descompactado o [MongoDB](https://www.mongodb.com/download-center#community) acesse a pasta diretorio "bin" onde encontram-se os arquivos realacionados à execução e gerenciamento do MongoDB.

2. Inicialize as instâncias do MongoDB usando o comando: "mongod --dbpath C:\mongodb3.4.7\bin\data".

3. Abra um novo terminal no diretorio C:\mongodb3.4.7\bin e execute o comando: "mongo --port 27017".

4. Para criar o banco "comentario" execute o comando: 
  * "use comentarios"
  * "var f1 = {id_carro:"1", title:"Teste", content:"Teste", last_update:"2017-09-22 21:29:16.327Z"}"
  * "db.comentarios.insert(f1)"
  * "db.comentarios.find()"

## Configuração da Aplicação
### VirtualEnv

1. Abra o projeto no Pycharm

2. Crie uma VirtualEnv Acesse File > Settings > Projetct: CadastroPacientes > ProejectEnterpreter > Create Virtual Env

3. Com a VirtualEnvCriada adicione os pacotes:
  * Django 1.11.4
  * Mysqlclient
  * MongoEngine

### Fazer a migração do banco (Model first)

1. Acessar o terminal dentro do Pycharm e executar o Migrations:(Certifique-se de que esteja no diretorio do arquivo manage.py do projeto)
* "Python manage.py makemigrations"
* "Python manage.py migrate"

### Executar a aplicação
1. Acessar o terminal dentro do Pycharm e executar:
* "python manage.py runserver"
  


