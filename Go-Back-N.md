Mejora del protocolo de parada y espera con Pipeling y Ventana deslizante.    
Permite al emisor enviar varios paquetes sin esperar confirmación (tamaño de ventana
menor que 2m) y el receptor solo almacena el paquete que espera recibir (tamaño de
ventana 1).    
El receptor solo contesta si el mensaje recibido es el que esperaba.    
Un ACK con un número mayor al esperado (en el emisor) valida todas las anteriores
(mejora la eficiencia en caso de pérdida de ACK).    
El emisor usa los temporizadores igual, que en Parada y Espera. Cuando salta un
temporizador, se reenvían todos las tramas pendientes de confirmar.    