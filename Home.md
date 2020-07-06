# Material de referencia

* Listado de agroquímicos autorizados por SENASA - [RESOLUCIÓN-934-2010-SENASA](http://www.senasa.gob.ar/normativas/resolucion-934-2010-senasa-servicio-nacional-de-sanidad-y-calidad-agroalimentaria)

* Autorización excepcional para cultivos menores - [RESOLUCIÓN-608-2012-SENASA](http://www.senasa.gob.ar/resolucion-6082012)

# Interpretación de los datos importados desde SENASA
* Dado un principio activo, si existe un único registro con columnas vacías para cultivo y residuo, se lo interpreta como EXENTO para todo cultivo (tal es el caso del "aceite de soja", entre otros). 
* Dado un principio activo, si existe algún registro específico a un cultivo que indique un valor no cero de residuo, no se tomará como exento aún si existe un registro con columnas vacías para cultivo y residuo (tal es el caso del "captan" o los "alcoholes grasos")