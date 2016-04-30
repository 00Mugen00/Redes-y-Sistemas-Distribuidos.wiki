Uno de los dos modos de acceso del WiFi, siendo este la versión distribuida.
Para escuchar el medio, o mira directamente el medio físico o mira su NAV (Vector de
asignación de Red).        

El protocolo MAC (CSMA-CA) sigue el siguiente proceso:       

• La estación que quiere enviar comprueba el medio hasta que está libra (como CSMA 1-
p)       
• Cuando el canal está libre espera un tiempo DIFS       
• Envía la trama RTS        
• La estación destino recibe la trama RTS, espera un tiempo SIFS y envía una trama CTS a
la estación que quiere emitir       
• La estación origen recibe la trama CTS, espera un tiempo SIFS y envía los datos       
• La estación destino recibe los datos, espera un tiempo SIFS y envía el ACK       
• El resto de equipos al recibir una trama RTS o CTS de los anteriores equipos, actualizan
su NAV para esperar el tiempo indicado en dichas tramas       

Si ocurre una colisión al enviarse una trama RTS, la estación espera un tiempo y vuelve a
probar a enviar.           
Si no se recibe el ACK, la estación entiende que ha habido una colisión, aplica backoff.
Debido a la alta posibilidad de colisión, los paquetes se pueden fragmentar, se usa el
protocolo de Parada y Espera.