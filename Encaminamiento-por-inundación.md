Encaminamiento de tipo [estático](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Encaminamiento-estático), basado en la _topología_ de la red.

Cada paquete que recibe el router por una interfaz, la reenvía por las otras interfaces.

Este algoritmo genera una gran cantidad de paquetes duplicados que sin cuidado pueden a llegar a haber una infinitud de ellos por la red.

Es necesario un control de paquetes ya enviados (para no volverlos a reenviar) y un control de saltos máximo permitido.

Este sencillo algoritmo permite encontrar el camino más corto y siempre llegará al menos un paquete al destino, pero en contra, genera mucho tráfico.