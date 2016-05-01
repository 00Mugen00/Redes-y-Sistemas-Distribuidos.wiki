Como se ha comentado, esta es una de las funciones principales del protocolo IPv4. Además, se pueden usar los propios datagramas de IPv4 para incluir mensajes sobre errores durante el encaminamiento de un datagrama (_ICMP_). Cada datagrama se encamina de forma independiente.

El algoritmo de encaminamiento (_casi_) siempre va a hacer seguir el mismo camino para un datagrama que quiere ir desde un host hasta otro. En cambio, pueden seguir otro camino si el datagrama va desde el otro host hasta el primero.

Los routers solo modifican el campo TTL (y por consiguiente, también el checksum) del datagrama, y nada más.

La estrategia más destacable es que cada nodo (que implementa al menos la capa de red) debe tener una tabla de encaminamiento que se rellenará de una forma determinada. Dicha tabla es usada por los algoritmos de encaminamiento para hacer llegar el datagrama a su destino. Estas tablas suelen ser de esta forma:

Identificador de red | Máscara | Siguiente salto | Identificador de interfaz
---------------------|---------|-----------------|--------------------------
192.168.1.0|/24|*|192.168.1.2 (eth1)
192.168.2.0|/24|Router 1 (192.168.1.1)|192.168.1.2 (eth1)
 | |Router 0 (192.168.0.1)|192.168.0.1 (eth0)

Véase las secciones:
- [Entrada de envío directo](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Entrada-de-env%C3%ADo-directo)
- [Entrada de envío indirecto](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Entrada-de-env%C3%ADo-indirecto)
- [Entrada por defecto](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Entrada-por-defecto)