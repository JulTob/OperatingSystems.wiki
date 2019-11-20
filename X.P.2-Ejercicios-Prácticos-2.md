# Planificación de procesos

> ####  1) ¿Puede  producirse  un  **cambio  de  contexto**  en  un  sistema  con  un  planificador  basado  en  el  algoritmo `primero el trabajo más corto`, además de cuando se bloquea o se termina el proceso? Razona la respuesta.

No. Porque no es expulsivo.









***

> ####  2) ¿Qué algoritmo de planificaci ́on ser ́a m ́as conveniente para optimizar el rendimiento de la UCP en un sistema que sólo tiene procesos en los cuales no hay entrada/salida?

FIFO. Para priorizar el uso de CPU y no tener que recordar contextos (N-1).












***

> ####  3) ¿Cu ́al de las siguientes políticas de planificación es más adecuada para un sistema de tiempo compartido? Argumenta razonadamente la respuesta.

> a)  Primero el trabajo m ́as corto. b)Round-Robin.  c)  Prioridades.  d)  FIFO

a) No: Puede producir tiempos de espera muy largo.

b) Round-Robin. Reparto equitativo. Todos van a ejecutar. Mucha interacción.

c) Prioridades. Puede producir innanición y tiempos de espera largo.

d) FIFO.  Produce innanición y tiempo de espera de usuario largo.
















***

> ####  4) ¿Cu ́al de las siguientes transiciones entre los estados de un proceso no se puede producir en un sistemacon un algoritmo de planificaci ́on no expulsivo?

> a)  Bloqueado a listo.  b)  Ejecutando a listo.  c)  Ejecutando a bloqueado.  d)  Listo a ejecutando.
b) Solo podria sacar un proceso por solicitud propia.










***

> ### 5) Sea un sistema que usa un algoritmo de planificaci ́on de procesosround-robincon una rodaja de tiempode 100 ms. En este sistema ejecutan dos procesos. El primero no realiza operaciones de E/S y el segundo solicita una operaci ́on de E/S cada 50 ms. ¿Cu ́al ser ́a el porcentaje de uso de la UCP?

```csv
| P1  |  P2 |
------------0
|  x  |  .  |
------------100
|  .  |  x  |
--------IO--150
|  x  |  .  |
------------250
|  .  |  x  |
--------IO--300
|  x  |  .  |
------------400
```
#### 100% de uso de la CPU








***

> ####  6) Considera  el  siguiente  conjunto  de  procesos  planificados  con  un  algoritmoround-robin con  1  u.t.  derodaja. ¿Cu ́anto tardan en acabar todos ellos?

Proceso | Llegada | Duración
-------:|:-------:|:---------
P1 | 2 | 8
P2 | 0 | 5
P3 | 1 | 4 
P4 | 3 | 3


T  | Ex | Cola | Rodajas | Rodajas Cola
--:|---:|:-----|:---------------:|:-------
0 | P2 | .        | 5           | .
1 | P3 | P2       | 4           | 4 
2 | P1 | P2, P3   | 8           | 4, 3
3 | P4 | P2, P3, P1 | 3         | 4, 3, 7
4 | P2 | P3, P1, P4 | 4    | 3, 7, 2
5 | 3 | 142 | 3 | 723 
6 | 1 | 423 | 7 | 232
7 | 4 | 231 | 2 | 326
8 | 2 | 314 | 3 | 261
9 | 3 | 142 | 2 | 612 
10 | 1 | 423 | 6 | 121 
11 | 4 | 231 | 1 | 215
12 | 2 | 31 | 2 | 15















***

> ####  7) En un sistema que usa un algoritmo de planificaci ́on de procesosround-robin, ¿cu ́antos procesos comom ́aximo  pueden  cambiar  de  estado  cuando  se  produce  una  interrupci ́on  del  disco  que  indica  que  se  haterminado una operaci ́on sobre el mismo?

 Un proceso, el que esperaba entrada salida.













***


> ### 8) Se tienen los siguientes trabajos a ejecutar:
Proceso | Unidades de tiempo | Prioridad
-------:|:------------------:|:---------
P1 | 8 | 2
P2 | 5 | 4
P3 | 2 | 2 
P4 | 7 | 3

> Los trabajos llegan en el orden 1, 2, 3 y 4, y la prioridad m ́as alta es la de valor 1. Se pide:a)  Escribir un diagrama que ilustre la ejecuci ́on de estos trabajos usando:1.  Planificaci ́on de prioridades no expulsiva.2.  Planificaci ́on c ́ıclica con una rodaja de tiempo de 2 u.t.3.  FIFO.b)  Indicar cu ́al es el algoritmo de planificaci ́on con menor tiempo medio de espera


##### Planificación no expulsiva:
```csv
CPU time 
t=   || 0  | 8  | 10 | 17 | 22 | [ut]
======================================
Exec || p1 | p3 | p4 | p2 |

```
timepo medio de espera:
```math
0 +8 + 10 + 17 
/4
= 8 ut
```
tiempo medio de respuesta
```math
8 + 10 + 17 + 22 
/4
= 14.25 ut
```


###### 2) Planificación ciclica
```csv
CPU time 
t=     || 0     | 2     |  4    | 6     | 8     | 10    | 12    | 14    | 16    | 17    | 19    | 21    | 22 | [ut]
======================================
P(t)   || p1(6) | p2(3) | p3(0) | p4(5) | p1(4) | p2(1) | p4(3) | p1(2) | p2(0) | p4(1) | p1(0) | p4(0) | .

```
timepo medio de espera:
```math
 ( 13 + 12 + 4 + 15) 
/4
= 11 ut

```
tiempo medio de respuesta
```math
21 + 17 + 6 + 22 
/4
= 16 ut
```

##### FIFO:
```csv
CPU time 
t=   || 0  | 8  | 13 | 15 | 22 | [ut]
======================================
Exec || p1 | p2 | p3 | p4 | .

```
timepo medio de espera:
```math
0 + 8 + 13 + 15 
/4
= 9 ut
```
tiempo medio de respuesta
```math
8 + 13 + 15 + 22 
/4
= 14.5 ut
```



