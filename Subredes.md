Aprovechamos las distintas clases de direcciones IP para crear subredes, que consiste en dividir una clase en uno o varios grupos de direcciones más pequeños. Usa una máscara de red para ayudar a identificar la red. En algunos casos, estas subredes se reutilizan en distintos sitios y, por tanto, no requieren pedir a la **ICANN** más direcciones IP.

Ayuda aún más al encaminamiento jerárquico permitiendo asociar uno (o más) identificadores de red por organización (y por tanto zona del planeta).

El número de IPs asignable a una subred son: 2^(32-mascara en número) - 2 (_hay dos IP reservadas_)

Véase las secciones:
- [Máscara de red](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Máscara-de-red)
- [Encaminamiento CIDR](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Encaminamiento-CIDR) (_incluye máscaras de tamaño variable_)