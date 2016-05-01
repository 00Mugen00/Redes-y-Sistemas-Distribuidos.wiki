La realidad de la red mundial es que hay demasiadas redes y es complicado aplicar directamente los anteriores algoritmos. Por tanto, los encaminadores mantienen, en su lugar, una tabla para como llegar a una región, en lugar de cada nodo de la red, exceptuando los nodos de su propia red. Estamos hablando de un algoritmo dinámico.

Estas regiones se definen con parte de las direcciones IP, que lo identifican y permiten encaminar el paquete hacia dicha región, donde una vez allí, los encaminadores de la región se encargarán de hacerlo entregar a su lugar.

Esto permite reducir en gran medida los recursos que necesitan cada nodo intermedio haciendo que conozcan menos sobre las redes ajenas.

En la actualidad, se usan dos protocolos que se ajustan a esta idea.