Encaminamiento de tipo [estático](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Encaminamiento-estático), basado en la _topología_ de la red.

Cuando llega un paquete, se elige aleatoriamente una de las interfaces (menos por cual vino) para enviarlo por ahi. Se pueden asignar una probabilidad distinta a cada interfaz.

Este algoritmo es muy simple y no requiere de información sobre la red. La cantidad de paquetes enviados es inferior, pero a la larga, un paquete puede estar mas tiempo por la red hasta llegar a su destino que otros.