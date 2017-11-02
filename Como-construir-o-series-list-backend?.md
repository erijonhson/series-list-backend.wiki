## Preparando o ambiente 

Para construir o projeto no Ubuntu salve o script abaixo com o nome _config.sh_. Note que, há uma linha do script que **`você talvez precisará fazer uma modificação`**: 

``` 
#!/bin/bash
echo
RUBY_VERSION="2.4.0"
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
rvm gemset use global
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
sudo apt-get -y install postgresql-${POSTGRESQL_VERSION}
sudo apt-get -y install postgresql-server-dev-${POSTGRESQL_VERSION}
sudo service postgresql start
# mais configurações em: https://www.postgresql.org/docs/9.3/static/
sudo -u postgres psql -c "CREATE ROLE root LOGIN PASSWORD '$POSTGRESQL_PASSWORD' SUPERUSER;"
sudo service postgresql restart
echo
echo
echo
# se quiser um terminal mais inteligente, descomente as linhas abaixo ;)
#echo "========================================================================"
#echo "# INSTALANDO E CONFIGURANDO O OH-MY-ZSH"
#echo "========================================================================"
#cd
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

Se você optou por usar o incrível `zsh`, caminhe para sua pasta pessoal (/home/`user name`) e adicione a seguinte linha no fim do arquivo _.zshrc_: 
```
[[ -s "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm" # Load RVM into a shell session *as a function*
```

Ao finalizar o processo de configuração verifique as versões do ruby, rails e postgresql em sua máquina fazendo:
```
ruby -v # ruby 2.4...
rails -v # Rails 5.0... 
psql --version # psql (PostgreSQL) 9.3... 
```

[Aqui](https://imasters.com.br/linguagens/ruby/subindo-uma-aplicacao-ruby-on-rails-5-em-um-servidor-linux/?trace=1519021197&source=single) há dicas interessantes sobre subir uma aplicação em produção com Rails. 

## Iniciando o Projeto 

Abra um terminal na pasta onde o projeto ficará e faça: 

```
rails new series-list-backend --api -d postgresql -T
```

Com isso `Rails` criou para você o esboço do projeto, instalou as [gems](https://www.ruby-lang.org/pt/libraries/) básicas para iniciá-lo e deixou-o com a seguinte estrutura: 

```
series-list-backend
    app/
        channels/
            application_cable/
                channel.rb
                connection.rb
        controllers/
            concerns/
                .keep
            application_controller.rb
        jobs/
            application_job.rb
        mailers/
            application_mailer.rb
        models/
            concerns/
                .keep
            application_record.rb
        views/
            layouts/
                mailer.html.erb
                mailer.text.erb
    bin/
        bundle
        rails
        rake
        setup
        spring
        update
    config/
        environments/
            development.rb
            production.rb
            test.rb
        initializers/
            application_controller_renderer.rb
            backtrace_silencers.rb
            cors.rb
            filter_parameter_logging.rb
            inflections.rb
            mime_types.rb
            new_framework_defaults.rb
            wrap_parameters.rb
        locales/
            en.yml
        application.rb
        boot.rb
        cable.yml
        database.yml
        environment.rb
        puma.rb
        routes.rb
        secrets.yml
        spring.rb
    db/
        seeds.rb
    lib/
        tasks/
            .keep
    log/
        .keep
        development.log
    public/
        robots.txt
    tmp/
        .keep
        cache
    vendor/
    .gitignore
    config.ru
    Gemfile
    Gemfile.lock
    Rakefile
    README.md
```

Aprenderemos em detalhes o que cada um desses arquivos fazem e quais ajustes necessários até concluirmos o `series-list-backend`.

## Versionando apropriadamente nossa api 

Como estamos construindo um Restful Web Service iremos prover serviços que serão consumidos a partir de [URIs](https://pt.wikipedia.org/wiki/URI) específicas. Nessa seção veremos como configurar os endpoints de serviços em Rails de forma a permitir diferentes versões para o servidor. 

Note, na estrutura do projeto, que temos a pasta `config`. Evidentemente colocaremos configurações do servidor nessa pasta. Para definir endpoints basta configurar o arquivo `config/routes.rb`. 

Para facilitar possíveis evoluções do servidor, temos que organizar nossas rotas apropriadamente. A ideia é fazer um endpoint para identificar o servidor, que chamaremos de /api, e um endpoint para identificar a versão que construiremos nesse tutorial, que chamaremos de /v1, como segue:

```
# arquivo config/routes.rb

Rails.application.routes.draw do
  # For details on the DSL available within this file, see http://guides.rubyonrails.org/routing.html

  namespace :api, defaults: { format: :json }, path: '/api' do # identifica o servidor
    namespace :v1, path: '/v1' do # identifica uma versão específica 
      # endpoints específicos para essa versão serão definidos aqui 
    end
  end
end
```

Dessa forma, se precisarmos evoluir o servidor, poderemos criar mais versões organizadamente, ou seja, criando novos namespaces com novos identificadores. 

## Configurando o banco de dados 

Abra o arquivo `config/database.yml`. Note que Rails é plausivelmente organizado, pois temos 3 bancos de dados por padrão:
 * development: banco de dados para equipe de desenvolvimento 
 * test: banco de dados para equipe de testes 
 * production: banco de dados real, o que persiste dados dos clientes 

Para nosso propósito de desenvolvimento, defina as configurações padrão da seguinte forma: 

```
default: &default
  adapter: postgresql
  encoding: unicode
  # For details on connection pooling, see rails configuration guide
  # http://guides.rubyonrails.org/configuring.html#database-pooling
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  user: root # usuário que criamos no script 
  password: 123456 # senha definida para o usuário root 
  host: localhost # não converter a senha para md5 
```

Abra um terminal, caminhe para a raiz do seu projeto e ordene ao `Rake` que crie o banco de dados fazendo:

```
rake db:create
```

Para conhecer mais comandos `Rake`, faça: 

```
rake -T
```

## Incluindo dependências ao projeto 

Em breve... 