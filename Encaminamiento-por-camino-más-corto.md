Encaminamiento de tipo [estático](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Encaminamiento-estático), basado en la _topología_ de la red.

Mediante unas tablas internas, se averigua por cual camino debe ir un paquete buscando siempre el camino mas corto. Se aprovecha de los algoritmos de Dijkstra o Bellman-Ford para rellenar sus tablas de forma automática (y solo una vez), o se rellenan de forma manual.

Es un algoritmo que no sobrecarga mucho la red de paquetes, intenta siempre enviar los paquetes por los caminos que cree que son el más corto, pero cuando hay cambios en la tipología de la red, se deben reiniciar estas tablas.