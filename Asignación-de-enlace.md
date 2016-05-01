* __Estática__ _capacidad para cada conexión, no óptimo para LANs_   
  * __TDM__
  * __FDM__
* __Dinámica__ _permiten responder a solicitudes inmediatas_   
  * __Round Robin__    
    Cada equipo tiene la posibilidad de transmitir. El equipo decide si aceptarla o no. Si lo acepta, transmite y el resto espera a su turno. Cuando acaba, pasa el turno a otro.     
    El control centralizado se hace mediante sondeo (polling)     
    El control distribuido se hace mediante paso del testigo (token passing)     
  * __Reserva__    
    El tiempo se divide en intervalos (como TDM). Cada estación reserva uno o varios intervalos de transmisión.    
    Útil para transmisiones continuas.     
  * __Competición__    
Todos los equipos compiten por acceder al medio. Son siempre de control
distribuido. Tienden a deteriorar el medio cuando hay una carga alta.      
Útil para transmisiones a ráfagas.