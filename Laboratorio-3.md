# Trabajo autónomo
## Sistemas de numeración
## Nombre: Willian José Elizalde
## Paralelo: A
## Fecha: 15/10/19
### De Binario a Decimal:
• Antes que nada, dado un número binario, necesitamos tomar un dígito a
la vez y multiplicarlo por (2 ^ x) donde x corresponde a la posición del
dígito. Al ver el ejemplo, será más fácil entender cómo hacerlo.
• Podemos hacer el número binario 100111 en su número decimal,
haciendo el siguiente cálculo:
• 1 x 2 5 + 0 x 2 4 + 0 x 2 3 + 1 x 2 2 + 1 x 2 1 + 1 x 2 0 =
• = 1 x 32 + 0 x 16 + 0 x 8 + 1 x 4+ 1 x 2 + 1 x 1 =
• = 32 + 0 + 0 +4 +2 + 1 = 39 .
• Como resultado, 39 representa el número equivalente del sistema
decimal.
• Entonces podemos decir lo siguiente:
• 100111 (2) = 39 (10)
### De Decimal a binario:
El sistema de números decimales tiene 10 valores posibles, los números del 0 al 9,
por cada valor posicional. Por el contrario, el sistema de número binarios, en base
de dos, tienen dos valores posibles que se representan por 0-1, por cada valor
posicional.
Pasos para pasar de decimal a binario
Si quieres pasar de decimal a binario es tan sencillo como ir dividiendo el
número entre dos y anotar en una columna, a la derecha, el resto.
En esa columna debes anotar un 0 si el resultado de la división es par, y un 1
si el resultado muestra un número impar.
El resultado que te permitirá conocer el número binario es leer de arriba hacia
abajo la lista de ceros y unos que nos haya salido.
El concepto más claro a la hora de convertir de decimal a binario está en ir
dividiendo entre 2 sucesivamente hasta que ya no podemos hacer la división.
Para hacer un ejemplo, vamos a pasar de decimal a binario el número 79:
•
• 79, es un número impar, por lo que tomamos el 1. Lo dividimos
entre 2 (39, redondeamos sin decimales).
• 39, es un número impar, tomamos otro 1. Lo dividimos entre dos
(19, igualmente redondeado, sin decimales).
• 19, también número impar, tomamos otro 1. Lo dividimos entre dos
(9, siempre redondeamos sin decimales).
• 9, otro número impar, por lo que tomamos otro 1. Lo dividimos
entre dos (4, redondeado hacia abajo, siempre).
• 4, es un número par, así que tomamos un 0. Lo dividimos entre dos
(2, división exacta por lo que no hay que redondear).
• 2, es número par, otro 0 que sacamos. Lo dividimos entre dos (1,
también división exacta).
• 1, número impar, tomamos otro 1.
• Ya hemos llegado al uno así que ya no se puede dividir más.
Apuntamos los resultados del primero al último y nos da que al
convertir de decimal a binario el número 79 nos sale 1111001.
## Operaciones con números binarios
### A. Suma
Operamos como en el sistema decimal: comenzamos a sumar desde la
derecha, en nuestro ejemplo, 1 + 1 = 10, entonces escribimos 0 en la fila
del resultado y llevamos 1 (este "1" se llama arrastre). A continuación, se
suma el acarreo a la siguiente columna: 1 + 0 + 0 = 1, y seguimos hasta
terminar todas las columnas (exactamente como en decimal).
### B. Multiplicación
El algoritmo del producto en binario es igual que en números decimales; 
aunque se lleva cabo con más sencillez, ya que el 0 multiplicado por
cualquier número da 0, y el 1 es el elemento neutro del producto.
### C. División
La división en binario es similar a la decimal, la única diferencia es que a la
hora de hacer las restas, dentro de la división, estas deben ser realizadas en
binario.