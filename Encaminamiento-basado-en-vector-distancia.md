Encaminamiento de tipo [dinámico](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Encaminamiento-dinánico).

Intenta buscar siempre el menor camino para un paquete a través de la información que recibe del resto de routers de la red. Cada nodo mantiene una tabla con las distancias mínimas de cada nodo. Cada cierto tiempo, esos nodos envían esas tablas a los adyacentes para que actualicen las tablas.

Estas tablas suelen tener la siguiente estructura (+ Ejemplo):

Identificador de red/nodo|Coste|Siguiente salto
-------------------------|-----|---------------
95.37.0.0/16 (Nodo A)|2|Nodo A
95.38.0.0/16 (Nodo B)|4|Nodo B
...|...|...
95.50.0.0/16 (Nodo N)|12|Nodo B