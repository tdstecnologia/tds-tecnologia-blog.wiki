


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

## Executar aplicação local

Para executar a aplicação local, dentro da pasta onde o projeto está compilado executamos:
```#bash
heroku local
```
ou
```#bash
heroku local web
```