* **Unicast** _Identifica a un único interfaz de red_
* **Anycast** _Un grupo de interfaces (de distintos nodos o no) que comparten esta dirección_
  * Un paquete que se envía a esta dirección lo recibe el nodo más cercano (desde el origen) y solo a uno.
  * Estas direcciones son iguales que las Unicast, la diferencia es que varias interfaces comparten esta dirección.
* **Multicast** _Usada por multiples hosts que quieren participar en un grupo multicast_

**Observación:** El broadcast ya no existe, es un modo especial del multicast llamado _all-nodes_ (ff02::1).

Las direcciones unicast y anycast se dividen en dos grupos lógicos:

![Esto es mio xd](https://dl.dropboxusercontent.com/u/102362150/ipv6-unicast.png)

En cambio, las direcciones multicast tienen la siguiente forma:

![Esto también es mio xd](https://dl.dropboxusercontent.com/u/102362150/ipv6-multicast.png)