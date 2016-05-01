La máscara de red permite identificar el identificador de red dado una dirección IP.  Se puede representar con notación decimal-punto o con un número (indicando el nº 1s).

Por ejemplo `192.168.2.213` con máscara de red `255.255.255.0` indica que el ID de red es `1926.168.2.0` (IP and Mascara), el ID de máquina seria invertir la máscara, dando `0.0.0.213` (IP and (not Mascara)).
- Por defecto, la máscara de red de una IP **clase A** es `255.0.0.0` - `/8`
- Por defecto, la máscara de red de una IP **clase B** es `255.255.0.0` - `/16`
- Por defecto, la máscara de red de una IP **clase C** es `255.255.255.0` - `/24`

^ Ir a [Subredes](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Subredes)
\> Siguiente sección [Encaminamiento CIDR](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Encaminamiento-CIDR)