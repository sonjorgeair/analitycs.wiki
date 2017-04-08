Welcome to the analitycs wiki!


Diego, pls actualmente colecta json desde la urls que le configures en las properties, muy simple

lo que falta es hacer que cada pool lo publique en una cola de kafka

esto deberia servirte

https://spring.io/blog/2015/04/15/using-apache-kafka-for-integration-and-data-processing-pipelines-with-spring

el flujo serìa algo asi como 

"collector" -> kafka -> "indexer service" -> noSQLDb ( elastic maybe) <- Mostrar los datos con kibana
                                          ->publicar otro mensaje en cola  -> gatillar el servicio de analitcys -> guardar resultados -> 

ojala te sirva de explicacion+

subirè un diagrama y podemos ir mirando.

puedes empezar sobre el mismo componente o uno nuevo.

Saludos
