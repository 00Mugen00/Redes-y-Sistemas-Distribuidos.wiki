El objetivo de este protocolo es conseguir que un nodo de la red pueda enviar información a otro nodo correctamente (_cual servicio postal_). Para ello se necesita además una (extensa) red de conmutación de paquetes. Este protocolo pertenece a la capa de red, y es el más importante de los que hay.

__Protocolo sin conexión:__ deja a mano de protocolos superiores establecer o no una conexión.

__Detección de errores:__ IP detecta errores en los paquetes, pero si los hay, se descartan y no hacen nada para intentar recuperarlos (se deja a manos de protocolos superiores).

__Primitivas IP:__ Enviar un paquete o Recibir un paquete

__Funcionalidades básicas:__
- Definir datagrama
- Definir el esquema de direccionamiento
- Trasladar los datos entre las capas de acceso a la red y las capas de transporte
- Encaminar datagramas
- Fragmentación y reensamblado de datagramas
- Control de congestión por descarte de paquetes