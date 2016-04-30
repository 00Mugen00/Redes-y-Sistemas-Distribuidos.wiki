• Estática capacidad para cada conexión, no óptimo para LANs    
- TDM    
- FDM   
• Dinámica permiten responder a solicitudes inmediatas    
   - Round Robin    
Cada equipo tiene la posibilidad de transmitir. El equipo decide si aceptarla o no.     
Si lo acepta, transmite y el resto espera a su turno. Cuando acaba, pasa el turno a
otro.     
El control centralizado se hace mediante sondeo (polling)     
El control distribuido se hace mediante paso del testigo (token passing)     
- Reserva    
El tiempo se divide en intervalos (como TDM). Cada estación reserva uno o varios
intervalos de transmisión.    
Útil para transmisiones continuas.     
- Competición    
Todos los equipos compiten por acceder al medio. Son siempre de control
distribuido. Tienden a deteriorar el medio cuando hay una carga alta.      
Útil para transmisiones a ráfagas.