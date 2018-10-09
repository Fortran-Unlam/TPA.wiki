# Logica

## Opciones de ¿Como se maneja el mapa?
-El mapa itera sobre las entidades que tiene y para decirles que se muevan, luego itera de nueva para fijarse si colisionan.

-El mapa itera sobre las entidades movimiento y viendo si colisionan al mismo tiempo, creo que no conviene 

-Cuatros pasos:
1-Mover todos
2-Ver si comieron fruta y hacerla crecer (recuperando la cola)
3-Ver si colisionaron y marcarlos a matar (sea que chocaron o se fueron del mapa)
4-Matar los marcados (víboras y frutas)

## Opciones para guardar las posiciones de las entidad del mapa:

-Cada entidad se este presente en el mapa se va a guardar en un array de entidades asi cada vez que se quiere comprobar colisiones se itera por todas las entidades.

-Guardar una matriz con la cantidad de entidades en cada posicion, para iterar solo en las entidades que estan en la misma posicion. Esto implica que cada entidad tiene que controlar que si se mueve tiene que incrementar un contador en la posicion que se acaba de mover y restar una posicion en donde abandona una posicion.


## Logica de coordenadas
Las coordenadas del mapa empiezan en (0,0). En cada posición puede haber una entidad, si bien por ahora son solo puntos, cuando sean imagenes tambien van a ocupar un solo lugar como si fuesen puntos porque vamos a redimensionar el mapa. Osea que cada coodenada del mapa va a tener un tamaño determinado, por ejemplo 30x30 entonces si una fruta está en la posicion (1,1) la fruta mide 30x30 pero en el mapa de coordenadas solo ocupa el lugar (1,1).