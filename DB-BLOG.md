

# DDL

Script da tabela **tb01_post**

``` #SQL
CREATE TABLE public.tb01_post (
	id int8 NOT NULL,
	titulo varchar(500) NULL,
	resumo varchar(500) NULL,
	texto text NULL,
	data_criacao timestamp NULL,
	data_publicacao timestamp NULL,
	publicado bool NULL,
	status_post int4 NULL,
	autor int8 NULL,
	CONSTRAINT tb01_post_pk PRIMARY KEY (id)
);
```

Sequence da tabela **tb01_post**
``` #SQL
CREATE SEQUENCE public.seq_tb01_post
```

Teste sequence
``` #SQL
 SELECT nextval('seq_tb01_post');
```

Script da tabela **tb02_usuario**

``` #SQL
CREATE TABLE public.tb02_usuario (
	id serial NOT NULL,
	nome varchar(500) NULL,
	email varchar(500) NULL,
	senha varchar(500) NULL,
	ativo bool NULL,
	data_criacao timestamp NULL,
	data_ativacao timestamp NULL,
	token_ativacao varchar(1000) NULL,
	data_criacao_token timestamp NULL,
	CONSTRAINT tb02_usuario_pk PRIMARY KEY (id)
);
```

## SQL

Deletar tabela

`drop table nome-da-tabela;`

Alterar senha

`ALTER USER postgres WITH PASSWORD 'nova_senha';`


