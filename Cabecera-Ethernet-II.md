• Preámbulo + SOT: 7 bytes de sincronización + 1 byte de inicio de trama.        
 
• Dirección de destino: Dirección MAC del equipo destino.         

• Dirección de origen: Dirección MAC del equipo que transmite el paquete.      
  
1 En los apuntes dice que son los dos, esto no me lo aclara mucho…       

• Tipo de Trama: tipo que tiene encapsulado en la siguiente capa de la torre de
protocolos.       

• Datos: Datos encapsulados en la trama Ethernet, tamaño variable. Puede contener un
relleno para cumplir con el tamaño mínimo.        

• FCS: CRC Checksum        

• (Curiosidad) Aquí hay un hueco para que el emisor vuelva a transmitir pasado un tiempo
(si va a transmitir más); son 12 bytes. Se llama interpacket gap.       