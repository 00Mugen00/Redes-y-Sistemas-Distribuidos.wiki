Estos paquetes sirven para informar de errores que ocurren durante el transporte de un datagrama. Van siempre dirigidos al host origen. Están encapsulados en datagramas IP.
Hay varios tipos de mensajes de error
* Destino inacalzanble
* Frenar origen
* Tiempo excedido (TTL = 0)
* Problemas con parámetros
* Redirección

No se generarán mensajes ICMP para un datagrama fragmentado que no sea el primero, para un datagrama de una dirección multicast o dirección especial.

Otra de las funciones de ICMP es diagnosticar problemas en la red. Estos mensajes son del tipo Petición y Respuesta (por pares).
Algunos de ellos son:
* Petición de eco y respuesta (ping)
* Petición de marca de tiempo y respuesta
* Petición de dirección de máscara y respuesta
* Petición de router y anuncio