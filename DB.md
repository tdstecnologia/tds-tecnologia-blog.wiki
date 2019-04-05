

# DDL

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