# Persistencia con Hibernate y Redis

Proyecto final de Java que consulta un conjunto de datos geográficos en MySQL, transforma entidades de Hibernate y almacena una representación de lectura en Redis.

## Flujo de datos

1. Los DAO consultan ciudades y países mediante Hibernate.
2. Los servicios transforman los datos en objetos para su serialización con Jackson.
3. El cliente Lettuce escribe y recupera los registros en Redis.
4. El programa mide el tiempo de lectura para un conjunto de identificadores en ambas fuentes. La comparación es exploratoria y depende de los datos, el entorno y el estado de la caché.

## Stack y requisitos

**Java 22** · Maven · Hibernate · MySQL · Redis · Lettuce · Jackson · P6Spy

El [`pom.xml`](pom.xml) define las dependencias y la versión de Java. Para ejecutar el flujo se requiere una instancia local de MySQL con un conjunto de datos compatible de ciudades, países e idiomas y una instancia de Redis. La secuencia de inicialización comienza en [`ApplicationRunner`](src/main/java/com/codegym/Service/App/ApplicationRunner.java).
