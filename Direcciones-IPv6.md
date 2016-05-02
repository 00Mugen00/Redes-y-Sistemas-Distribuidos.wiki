Las direcciones IPv6 usan notación hexadecimal dos puntos (_el nombre inventao que se note_). Permite simplificación de direcciones eliminando secciones con ceros consecutivos.

(Un ejemplo) `1080:0000:0000:0000:0008:0198:FE1C:418A` → `1080::8:198:FE1C:418A`

**Solo se puede simplificar una vez**. (**¡¡**_Hay más abajo de la foto_**!!**)

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/Ipv6_address-es-corrected.svg/1024px-Ipv6_address-es-corrected.svg.png)

Tabla de direcciones reservadas en IPv6:

Dirección|Longitud del prefijo|Descripción|Notas
---------|--------------------|-----------|-----
::|128 bits|Dirección global|como el 0.0.0.0 en IPv4
::1|128 bits|loopback|equivalente a los 127.x.x.x
::ffff:x.y.z.t|96 bits|direcciones IPv4 en IPv6|
ff01:: o ff02::|8 bits|Multicast reservadas|