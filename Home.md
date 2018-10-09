# Logica

## Opciones de ¿Como se maneja el mapa?
    -El mapa itera sobre las entidades que tiene y para decirles que se muevan, luego itera de nueva para fijarse si colisionan.
    -El mapa itera sobre las entidades movimiento y viendo si colisionan al mismo tiempo, creo que no conviene 

## Opciones para guardar las posiciones de las entidad del mapa:

    -Cada entidad se este presente en el mapa se va a guardar en un array de entidades asi cada vez que se quiere comprobar colisiones se itera por todas las entidades.
    -Guardar una matriz con la cantidad de entidades en cada posicion, para iterar solo en las entidades que estan en la misma posicion. Esto implica que cada entidad tiene que controlar que si se mueve tiene que incrementar un contador en la posicion que se acaba de mover y restar una posicion en donde abandona una posicion.


