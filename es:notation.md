# notación

## la base

La notación básica que se usa en el bot tiene este formato `X`d`Y`.

Donde: 
* `X` es el número de dados a lanzar (entre 1 y 20)
* `Y` es el número de caras del dado (entre 1 y 100)

El bot responderá al mensaje del comando con los resultados de cada tirada de dados, y la suma total de la tirada.

## bonus fijos

Los bonus, ya sean positivos o negativos, se sumarán al resultado de la tirada. Se pueden concatenar y usar en cualquier orden siempre que estén precedidos por un símbolo (`+` o `-`). Por ejemplo: `+1+1d20` es igual que `1d20+1`. Pero no `1+1d20` puesto que no hay símbolo precediendo el uno. Como norma general, escribe primero las tiradas de dados y luego todos los bonos.

## bonus variables

Los bonus también pueden ser tiradas de dados secundarias. `1d20+1d6` o `12d6-1d4` son tiradas válidas que sumarán o restarán el resultado dependiendo del signo que aplique. Los bonus variables y los fijos se pueden escribir en cualquier orden, con la salvedad de que los bonus fijos siempre deben estar precedidos de símbolo.

## modificadores

Hay un modificador especial para las tiradas de dados que permite retirar el dado de mayor o menor valor. Si se escribe una tirada de dados con el sufijo `-H` o `-L` se retirará de el valor más alto o más bajo respectivamente.

Los resultados de todas las tiradas serán visibles, simplemente no se tendrá cuenta el valor retirado para la suma total. De esta forma se puede hacer una tirada clásica de DnD de cuatro dados de seis caras y retirar el de menor valor: `4d6-L`; o una tirada de DnD de desventaja tirando dos dados de veinte caras y retirando el mayor: `2d20-H`.
