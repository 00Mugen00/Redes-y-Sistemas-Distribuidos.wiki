Uno de los algoritmos intradominio más importantes. Se basa en el [_vector distancia_](https://github.com/00Mugen00/Redes-y-Sistemas-Distribuidos/wiki/Encaminamiento-basado-en-vector-distancia).
RIP añade una nueva columna a la tabla: **métrica**.

La métrica es el número de saltos que hay entre el router origen y la red destino: puede haber de 0 a 15 saltos, el 16 indica ∞.

Cada router difunde su vector distancia cada 30 segundos a sus vecinos.

El vector distancia incluye una lista de hasta 25 subredes de destino del AS.

Si un router no recibe ningún mensaje pasados 3 minutos o el resto no recibe ninguno de ese router, se considera que el enlace ha caído, o los demás nodos consideran que él ha caído.