![](https://upload.wikimedia.org/wikipedia/commons/9/9e/Clase_direcciones_IP.png)
* __Clase A__ `  1.0.0.0 - 127.255.255.255`
* __Clase B__ `128.0.0.0 - 191.255.255.255`
* __Clase C__ `192.0.0.0 - 233.255.255.255`
* __Clase D__ `224.0.0.0 - 139.255.255.255`
* __Clase E__ lo que queda

Se divide las IP en clases. Con ello podemos conseguir el encaminamiento jerárquico que consiste en una ayuda para muchos de los encaminadores ya que usan el identificador de red para saber por donde tienen que reenviar un datagrama en lugar de usar la dirección al completo.
A parte de esas clases, hay otras direcciones IP especiales con un funcionamiento especial:
* `0.0.0.0` – la máquina local
* `RED.0.0.0` – `RED.0.0` – `RED.0` – identificador de red
* `0.HOST` – `0.0.HOST` – `0.0.0.HOST` – una máquina en la red local
* `255.255.255.255` – broadcast en la red local
* `RED.255.255.255` – `RED.255.255` – `RED.255` – broadcast en una red remota
* `127.x.x.x` – loopback

RED se refiere al identificador de red (ej.: 192.168.2.0) pero quitando la parte de los hosts (192.168.2)
HOST se refiere a la parte de los hosts (ej.: 192.168.2.103 queda a 103)