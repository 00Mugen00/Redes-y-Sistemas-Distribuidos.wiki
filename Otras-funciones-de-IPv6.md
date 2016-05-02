### Seguridad de Nivel de Red
Internet Protocol Security (IPSec) es un protocolo para cifrado y autenticación de paquetes IP entre dos hosts (o más). En IPv4 era un protocolo no obligatorio. Ahora, con IPv6, es obligatorio implementarlo en todos los nodos (que implementen capa de red o superior).

### Procesamiento simplificado en los routers (IPv6)
Las simplificaciones hechas en la cabecera de los paquetes reducen el coste computacional de enviar y recibir paquetes y de encaminarlos (en los routers).

La cabecera elimina los campos usados raramente.

Los routers con IPv6 no hacen fragmentación.

No hay checksums.

### Soporte mejorado para las extensiones y opciones
La cabecera se extiende mediante una especie de identificador que indica de que tipo es la siguiente cabecera. Las cabeceras de las opciones tienen todas también un campo next header hasta llegar a la cabecera del siguiente protocolo, o indicar que no hay mas.

### Jumbogramas
El tamaño de los paquetes IPv6 (como de v4) son de 64KiB (216 bytes). Pero con una cabecera extra y poniendo el campo Payload Length a 0 podemos extender el tamaño del paquete hasta los 4GiB