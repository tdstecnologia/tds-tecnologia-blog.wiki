# Fluxo de Versionamento do projeto Blog

## Features

Para iniciar a tarefa
```#bash
git checkout develop
git checkout -b feature-id
```

Após concluir a tarefa faça o commit seguindo o padrão:
```#bash
git add .
git commit -m "[feature-id] - Descrição da issue"
```

Atualiaze a branch develop
```#bash
git checkout develop
git pull --rebase
```

Atualize sua tarefa
```#bash
git checkout feature-id
git rebase develop
```

Faça o envio para o repositório
```#bash
git push origin feature-id
```

Após o envio faça a solicitação de **Pull Request** e aguarde até que seu código
seja revisado e aprovado.


## Releases

## Bugs

### Bugs na Release
Correção de erros encontrados na branch **release**(ambiente de homologação)

### Bugs na master
Correção de erros encontrados na branch **master**(ambiente de produção)

## Produção
Publicação no ambiente de Produção