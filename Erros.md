# Erros da Aplicação


## Erro ao executar a aplicação
Esse erro ocorre por não tem sido criado nenhum bean gerenciado. 
Nenhuma classe foi anotada com **@Named**

``` #java
01:14:13 web.1   |  GRAVE: Exception sending context initialized event to listener instance of class [org.jboss.weld.environment.servlet.Listener]
01:14:13 web.1   |  java.lang.IllegalStateException: Singleton not set for STATIC_INSTANCE => []
01:14:13 web.1   |      at org.jboss.weld.bootstrap.api.helpers.RegistrySingletonProvider$RegistrySingleton.get(RegistrySingletonProvider.java:28)
01:14:13 web.1   |      at org.jboss.weld.Container.instance(Container.java:53)
01:14:13 web.1   |      at org.jboss.weld.SimpleCDI.<init>(SimpleCDI.java:76)
01:14:13 web.1   |      at org.jboss.weld.environment.WeldProvider$EnvironmentCDI.<init>(WeldProvider.java:45)
01:14:13 web.1   |      at org.jboss.weld.environment.WeldProvider.getCDI(WeldProvider.java:61)
01:14:13 web.1   |      at javax.enterprise.inject.spi.CDI.current(CDI.java:60)
```

## Mensagem de erro
Ocorre porque algum componente de input não está dentro de elemento ```<h:form>```
``` #html
The button/link/text component needs to have a Form in its ancestry. Please add <h:form>.
```