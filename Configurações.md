
## Download e Configuração o servidor Apache TomCat

[Download Apache Tomcat 9.0.17 64 bits Windows.zip](https://www-eu.apache.org/dist/tomcat/tomcat-9/v9.0.17/bin/apache-tomcat-9.0.17-windows-x64.zip)


### Configuração do usuário

Para configurar um usuário no tomcat precisamos adicionar no arquivo ` $TOMCAT_HOME/conf/tomcat-users.xml` o usuário, senha e regras de acesso.

Neste exemplo estamos configurando:

usuario: **admin**

senha: **admin**

com acesso: manager-gui,manager-script,admin

``` #xml
 <role rolename="manager-gui"/>
 <user password="admin" roles="manager-gui,manager-script,admin" username="admin"/>
```

Resultado
``` #xml
<?xml version="1.0" encoding="UTF-8"?>
<tomcat-users xmlns="http://tomcat.apache.org/xml" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="1.0" xsi:schemaLocation="http://tomcat.apache.org/xml tomcat-users.xsd">
    <role rolename="manager-gui"/>
    <user password="admin" roles="manager-gui,manager-script,admin" username="admin"/>
</tomcat-users>
```

Configurar JNDI no TomCat

[Configuração](https://docs.jboss.org/weld/reference/1.0.0/en-US/html/environments.html#d0e4998)