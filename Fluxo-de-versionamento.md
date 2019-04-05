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
git commit -m "[feature-id] - Título da issue"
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
Gerando release para homologação

Atualize a branch develop
```#bash
git checkout develop
git pull --rebase
```

Crie a branch de homologação e envie pro repositório
```#bash
git checkout -b release-x.x.x develop
git push origin release-x.x.x
```

Junte a branch **release-x.x.x** com a **develop** e envie pro repositório
```#bash
git checkout develop
git merge --no-ff release-x.x.x
git push origin develop

```

## Produção
Publicação no ambiente de Produção

Atualize a branch **master**
```#bash
git checkout master
git pull --rebase
```

Junte a branch **master** com a **release**
```#bash
git merge --no-ff release-x.x.x
```
Faça a atualização da branch **master** no repositório
```#bash
git push origin master
```

Atualize a tag de versionamento
```#bash
git tag -a v1.x.x master
git push --tags
```

## Bugs


### Bugs na master - **Hotfix**
Correção de erros encontrados na branch **master**(ambiente de produção)

Atualize a branch **master**
```#bash
git checkout master
git pull --rebase
```

Crie a branch hotfix-id para iniciar a correção
```#bash
git checkout -b hotfix-id master
```

Após concluir a correção faça o commit no seguinte padrão
```#bash
git add .
git commit -m"[hotfix-id] - Título da issue"
```

Junte o **hotfix** com a **master**
```#bash
git merge --no-ff hotfix-id
git push origin master
```

Atualize a branch develop
```#bash
git checkout develop
git pull --rebase
```

Junte o hotfix na branch develop
```#bash
git merge --no-ff hotfix-id
```

Faça o envio da branch **develop**para o repositório
```#bash
git push origin develop
```

### Bugs na Release - bugfix
Correção de erros encontrados na branch **release**(ambiente de homologação)

Atualize a branch **master**
```#bash
git checkout master
git pull --rebase
```

Crie a branch hotfix-id para iniciar a correção
```#bash
git checkout -b bugfix-id master
```

Após concluir a correção faça o commit no seguinte padrão
```#bash
git add .
git commit -m"[bugfix-id] - Título da issue"
```

Junte o **bugfix** com a **master**
```#bash
git merge --no-ff bugfix-id
git push origin master
```

Atualize a branch develop
```#bash
git checkout develop
git pull --rebase
```

Junte o **bugfix** na branch **develop**
```#bash
git merge --no-ff bugfix-id
```

Faça o envio da branch **develop**para o repositório
```#bash
git push origin develop
```


