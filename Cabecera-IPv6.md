![](https://upload.wikimedia.org/wikipedia/commons/6/6b/IPv6_header_rv1.png)

* __Version__ _6 en este caso_
* __Clase de tráfico__ _parámetros sobre el transporte del propio datagrama, como velocidad, prioridad, rendimiento…_
* __Flow Label__ _Puede ser 0 o contener un valor de secuencia (útil para VoIP, TV…)_
* __Payload Length__ _Tamaño de los datos (no incluye la cabecera) o 0 si es jumbograma_
* __Next Header__ _Indica de que tipo es la siguiente cabecera (la que viene después de esta): cabeceras de opciones o extensiones, o directamente la cabecera de la siguiente capa (la de transporte)_
* __Hop Limit__ _Igual que TTL, pero con un nombre mas acorde_