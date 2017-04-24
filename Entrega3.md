## Modelo de datos

![](https://github.com/d22m9p92/IngWeb/blob/master/Imagenes/Modelo%20de%20datos.png)

## Diagrama de estados de contenido

![](https://github.com/d22m9p92/IngWeb/blob/master/Imagenes/Diagrama%20de%20%20Estados%20de%20contenido.png)

Al dar de alta una subasta , la misma ingresa en estado activo.
El usuario que publicó la subasta puede editarla , o cualquier otro usuario puede modificarla , por ejemplo cambiando  el precio de la misma realizando ofertas, la subasta sigue estando activa
Una subasta pasa a estado finalizada cuando llega a la fecha limite colocada por el usuario que la dio de alta, en este momento el sistema actualiza la fecha vigencia hasta de la misma y pasa a estado finalizada
El usuario que dio de alta la subasta puede cancelarla si así lo desea y en este momento pasa a estado cancelada

## Diagrama de páginas de contenido

![](https://github.com/d22m9p92/IngWeb/blob/master/Imagenes/Flujo%20de%20P%C3%A1ginas.png)

Al momento de subastar surgen diferentes flujos dependiendo si el usuario se encuentra o no registrado. Además representamos el flujo de páginas necesario para vender un producto o cancelar una subasta realizada, en ambos casos es necesario encontrarse logueado. 
Estos son los principales casos relacionados con la manipulación y gestión del contenido.

