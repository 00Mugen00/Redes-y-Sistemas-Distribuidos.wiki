Basado en CSMA 1-persistente.      

Cuando se detecta que ha habido una colisión, el equipo detector envía una señal de
interferencia y los equipos emisores esperan un tiempo aleatorio para volver a empezar.
El tiempo de espera después de una colisión se va incrementando por cada reintento.
Obliga a que las tramas tengan un tamaño mínimo para poder detectar colisiones.       

(Funcionamiento Backoff) Si se ha reintentado n = 16 veces, el equipo abandona la
transmisión. En caso contrario (n < 16), el equipo selecciona un número aleatorio k con
igual probabilidad que el conjunto {0, 1, 2, … , 2m - 1} donde m = min {10, n}. El nodo
espera 512·k tiempos de bit (en un canal de ancho de banda de 10 Mbps, son 10-7s).      