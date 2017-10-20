## Preparando o ambiente 

Para construir o projeto salve o script abaixo com o nome _config.sh_:

```
#!/bin/bash
echo
RUBY_VERSION="2.4.2"
RAILS_VERSION="5.0.2"
POSTGRESQL_VERSION="9.3"
POSTGRESQL_PASSWORD="123456"
NODE_VERSION="6"
echo
echo
echo
echo
echo "========================================================================"
echo "# ATUALIZANDO O SISTEMA OPERACIONAL"
echo "========================================================================"
sudo apt-get update && sudo apt-get upgrade -y
echo
echo
echo
echo
echo "========================================================================"
echo "# INSTALANDO E CONFIGURANDO O RUBY NA VERSAO: ${RUBY_VERSION}"
echo "========================================================================"
sudo apt-get install libgdbm-dev libncurses5-dev automake libtool bison libffi-dev
gpg2 --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
curl -sSL https://get.rvm.io | bash -s stable 
source ~/.rvm/scripts/rvm --auto-dotfiles
rvm install ${RUBY_VERSION}
rvm use ${RUBY_VERSION} --default
ruby -v
touch ~/.gemrc
echo 'gem: --no-rdoc --no-ri' >> ~/.gemrc
echo
echo
echo
echo
echo "========================================================================"
echo "# INSTALANDO E CONFIGURANDO O RAILS NA VERSAO: ${RAILS_VERSION}"
echo "========================================================================"
\curl -sSL https://deb.nodesource.com/setup_${NODE_VERSION}.x | sudo -E bash -
sudo apt-get update
sudo apt-get install nodejs -y
gem install rails -v ${RAILS_VERSION}
PATH=$PATH:$HOME/.rvm/bin
[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm"
echo
echo
echo
echo
echo "========================================================================"
echo "# INSTALANDO E CONFIGURANDO O POSTGRESQL"
echo "========================================================================"
sudo apt-get -y install python-software-properties
# execute _lsb_release -c_ e mude **xenial** (Ubuntu 16.04) pelo codename indicado 
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main" > /etc/apt/sources.list.d/postgresql.list'
sudo apt-get update
sudo apt-get install postgresql-${POSTGRESQL_VERSION}
echo "host    all             all             0.0.0.0/0               md5" | sudo tee -a /etc/postgresql/$POSTGRESQL_VERSION/main/pg_hba.conf
sudo service postgresql start
sudo -u postgres psql -c "CREATE ROLE root LOGIN PASSWORD '$POSTGRESQL_PASSWORD' NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;"
sudo service postgresql restart
echo
echo
echo
# se quiser um terminal mais inteligente, descomente as linhas abaixo ;)
#echo "========================================================================"
#echo "# INSTALANDO E CONFIGURANDO O OH-MY-ZSH"
#echo "========================================================================"
#sudo apt-get update
#sudo apt-get install zsh -y
#echo "# setup zsh" >> .profile
#echo "export SHELL=/bin/zsh" >> .profile
#git clone git://github.com/robbyrussell/oh-my-zsh.git ~/.oh-my-zsh
#cp ~/.oh-my-zsh/templates/zshrc.zsh-template ~/.zshrc
```

Em seguida abra um terminal, caminhe para a pasta onde você salvou o script e digite os comandos:
```
chmod a+x config.sh
./config.sh
```

Ao finalizar o processo de configuração verifique a versão do ruby e do rails em sua máquina fazendo:
```
ruby -v # ruby 2.4.0
rails -v # rails 5.0.2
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