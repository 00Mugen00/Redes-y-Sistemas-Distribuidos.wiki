Unen dos segmentos de una misma red o hacen una traducción entre dos redes de
distinto protocolo MAC. Implementan hasta el nivel de enlace.      
Reciben una trama (la almacenan), comprueban su checksum, la analizan y la pasan por la
subred correspondiente.         

Tipos de puente:      
• Transparentes interconectar redes iguales en el protocolo de enlace      
• Básico reenvían los paquetes a todos los puertos distintos al origen.      
• De aprendizaje mediante una tabla de direcciones MAC, decide por que puerto
enviar dicho paquete, en lugar de enviar a todos. Si no sabe donde enviar, envía a
todos.        
• De traducción interconectar redes con distinto protocolo de enlace, pero son
problemáticos debido a la diferencia entre los distintos protocolos de enlace.        