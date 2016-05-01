![Ethernet II Frame Header](https://upload.wikimedia.org/wikipedia/commons/thumb/4/42/Ethernet_frame.svg/1024px-Ethernet_frame.svg.png)
* Preámbulo + SOT: 7 bytes de sincronización + 1 byte de inicio de trama.        
* Dirección de destino: Dirección MAC del equipo destino.         
* Dirección de origen: Dirección MAC del equipo que transmite el paquete.
* Tipo de Trama: tipo que tiene encapsulado en la siguiente capa de la torre de
protocolos.
* Datos: Datos encapsulados en la trama Ethernet, tamaño variable. Puede contener un
relleno para cumplir con el tamaño mínimo.
* FCS: CRC Checksum
* (Curiosidad) _Aquí hay un hueco para que el emisor vuelva a transmitir pasado un tiempo
(si va a transmitir más); son 12 bytes. Se llama interpacket gap._