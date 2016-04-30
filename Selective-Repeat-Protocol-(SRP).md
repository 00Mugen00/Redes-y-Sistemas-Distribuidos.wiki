Mejora el protocolo Go-Back-N.     
Solo se retransmiten las tramas no confirmadas.    
El emisor tiene un tamaño de ventana 2m-1, solo reenvía tramas cuando salta el
temporizador o a petición del receptor (NAK).    
El receptor necesita un tamaño de ventana igual que el emisor. Si recibe una trama fuera
de orden (pérdida de trama) envía una confirmación negativa NAK indicando la trama
que esperaba recibir.     
Un ACK con un número mayor al esperado (en el receptor) valida las anteriores.