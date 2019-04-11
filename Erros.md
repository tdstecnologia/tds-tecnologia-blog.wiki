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
01:14:13 web.1   |      at org.jboss.weld.servlet.WeldInitialListener.contextInitialized(WeldInitialListener.java:94)
01:14:13 web.1   |      at org.jboss.weld.servlet.api.helpers.ForwardingServletListener.contextInitialized(ForwardingServletListener.java:34)
01:14:13 web.1   |      at org.jboss.weld.environment.servlet.Listener.contextInitialized(Listener.java:122)
01:14:13 web.1   |      at org.apache.catalina.core.StandardContext.listenerStart(StandardContext.java:4682)
01:14:13 web.1   |      at org.apache.catalina.core.StandardContext.startInternal(StandardContext.java:5150)
01:14:13 web.1   |      at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:183)
01:14:13 web.1   |      at org.apache.catalina.core.ContainerBase$StartChild.call(ContainerBase.java:1377)
01:14:13 web.1   |      at org.apache.catalina.core.ContainerBase$StartChild.call(ContainerBase.java:1367)
01:14:13 web.1   |      at java.util.concurrent.FutureTask.run(Unknown Source)
01:14:13 web.1   |      at org.apache.tomcat.util.threads.InlineExecutorService.execute(InlineExecutorService.java:75)
01:14:13 web.1   |      at java.util.concurrent.AbstractExecutorService.submit(Unknown Source)
01:14:13 web.1   |      at org.apache.catalina.core.ContainerBase.startInternal(ContainerBase.java:902)
01:14:13 web.1   |      at org.apache.catalina.core.StandardHost.startInternal(StandardHost.java:831)
01:14:13 web.1   |      at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:183)
01:14:13 web.1   |      at org.apache.catalina.core.ContainerBase$StartChild.call(ContainerBase.java:1377)
01:14:13 web.1   |      at org.apache.catalina.core.ContainerBase$StartChild.call(ContainerBase.java:1367)
01:14:13 web.1   |      at java.util.concurrent.FutureTask.run(Unknown Source)
01:14:13 web.1   |      at org.apache.tomcat.util.threads.InlineExecutorService.execute(InlineExecutorService.java:75)
01:14:13 web.1   |      at java.util.concurrent.AbstractExecutorService.submit(Unknown Source)
01:14:13 web.1   |      at org.apache.catalina.core.ContainerBase.startInternal(ContainerBase.java:902)
01:14:13 web.1   |      at org.apache.catalina.core.StandardEngine.startInternal(StandardEngine.java:262)
01:14:13 web.1   |      at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:183)
01:14:13 web.1   |      at org.apache.catalina.core.StandardService.startInternal(StandardService.java:423)
01:14:13 web.1   |      at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:183)
01:14:13 web.1   |      at org.apache.catalina.core.StandardServer.startInternal(StandardServer.java:928)
01:14:13 web.1   |      at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:183)
01:14:13 web.1   |      at org.apache.catalina.startup.Tomcat.start(Tomcat.java:455)
01:14:13 web.1   |      at webapp.runner.launch.Main.main(Main.java:289)
```