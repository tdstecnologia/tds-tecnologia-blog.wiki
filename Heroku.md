


# HEROKU

## Heroku cli

Download e instalação do [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

Verificar versão o heroku cli
```#bash
heroku --version
```


Login via CLI
```#bash
heroku login -i
```

## Logs

Ver logs da aplicação
```#bash
heroku logs --tail
```

Selecionar quantidades de linhas de log
```#bash
heroku logs -n 200
```

## Informações da aplicação

```#bash
heroku apps:info -a tds-tecnologia-blog
```

## Executar aplicação local

Para executar a aplicação local, dentro da pasta onde o projeto está compilado executamos:
```#bash
heroku local
```
ou
```#bash
heroku local web
```

Executar a aplicação local, sem ambiente heroku
```#bash
java -jar target/endorsed/webapp-runner.jar target/*.war
```



## Instalação de Plugins

Plugin para executar a aplicações java no ambiente local
```#bash
heroku plugins:install java
```

Plugin para publicação do arquivo .war
```#bash
install heroku-cli-deploy
```

## Publicação

Publicando o arquivo **.war** 
```#bash
heroku war:deploy target/<nome_arquivo_war>.war --app <heroku-app-nome>
```


## Banco de Dados
Criar banco de dados para a aplicação
```#bash
heroku addons:create heroku-postgresql:hobby-dev --app nome-do-app
```


### Obter informação do banco de dados
```#bash
heroku pg:info --app nome-do-app
```

### Conectar no BD da aplicação via CMD

Para realizar essa conexão é necessário adicionar na variável de ambiente **Path** o local de instalação
da ferramenta psql: 

`C:\Program Files\PostgreSQL\10\bin`

preferencialmente utilize a mesma versão do banco criado no heroku.

```#bash
heroku pg:psql --app nome-do-app
```

