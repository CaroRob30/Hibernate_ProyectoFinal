# Persistencia con Hibernate y Redis

Proyecto final de Java sobre dos formas de consultar el mismo catálogo geográfico. MySQL conserva los datos de ciudades, países e idiomas. El programa carga parte de ese catálogo en Redis para comparar la lectura por identificador.

Los DAO consultan MySQL con Hibernate. Los servicios preparan los objetos de lectura, Jackson los serializa y Lettuce los guarda y consulta en Redis. El programa mide los tiempos de ambas lecturas para el mismo conjunto de identificadores. El resultado depende de los datos, del entorno y del estado de la caché.

## Ejecución local

Usa Java 22 y Maven. El [POM](pom.xml) declara Hibernate, MySQL, Redis, Lettuce, Jackson y P6Spy. Antes de iniciar, prepara una base MySQL con datos geográficos compatibles y una instancia de Redis. El flujo empieza en [ApplicationRunner](src/main/java/com/codegym/Service/App/ApplicationRunner.java).
