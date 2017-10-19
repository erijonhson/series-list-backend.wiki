## Preparando o ambiente 

Para construir o projeto, temos que:

* Instalar dependências:
```
sudo apt-get install -y git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev \
                        libsqlite3-dev sqlite3 libxml2-dev libcurl4-openssl-dev python-software-properties \
                        libffi-dev nodejs libgdbm-dev libncurses5-dev automake libtool bison libxslt1-dev

```
* Instalar e configurar o RVM:
```
\curl -sSL https://get.rvm.io | bash -s stable
source ~/.rvm/scripts/rvm
rvm requirements
```
* Instalar o Ruby:
``` 
rvm install 2.4.0
rvm use 2.4.0 --default
touch ~/.gemrc
``` 
* Instalar o Rails:
``` 
\curl -sSL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get update
sudo apt-get install nodejs -y
gem install rails -v 5.0.2
``` 

## Iniciando o Projeto 

Abra um terminal na pasta onde o projeto ficará e faça: 

```
rails new series-list-backend --api -d postgresql -T
```

Com isso **Rails** criou para você o esboço do projeto com a seguinte estrutura: 

```
Estrutura aqui em breve...
```

Mais em breve...