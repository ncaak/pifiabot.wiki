# comandos básicos

## /t o /tira

**uso**
```
/t [notación] [texto]
```
**uso alternativo**
```
/tira [notación] [texto]
```

Este comando se usa para lanzar cualquier conjunto de dados. Acepta todas las notaciones y ofrece el resultado unitario de cada dado y la suma total. El mensaje devuelto estará unido al mensaje original mediante una respuesta, por lo que siempre se podrá comprobar el mensaje original que lanzó el comando. Se puede incluir texto en el comando (será ignorado por el bot) para darle contexto a la tirada en el caso en el que haya varias seguidas.

Por ejemplo `/t 1d20+12 Iniciativa` hará una tirada de un dado de veinte caras y sumará 12, ignorando el texto. El mensaje de respuesta del bot mostrará solo el resultado, por ejemplo `1d20[1]+12 = 13` y será una respuesta al mensaje original.

Si no se envía una notación, el comando `/t` lanza por defecto un dado de veinte caras. Esto también es cierto si solo se manda un bonus fijo. Por ejemplo `/t` devolverá `1d20[7]` o `/t +10` devolverá `1d20[13]+10 = 23`.

## /repite

**uso**
```
/repite número_de_repeticiones notación [texto]
```

Este comando se usa para lanzar una tirada un número `x` de veces. Sería el equivalente a escribir el comando `tira` x veces. Los resultados son individuales y no se suman al total. El comando se usa principalmente para sumar el mismo bono de forma repetitiva.

Por ejemplo `/repite 6 1d20+1` devolverá como respuesta:
```
1d20[6] +1 = 7
1d20[9] +1 = 10
1d20[13] +1 = 14
1d20[17] +1 = 18
1d20[8] +1 = 9
1d20[11] +1 = 12
```

El texto es opcional y será ignorado por el bot, pero el número de repeticiones y la notación en este caso son obligatorias.

## /pj

**uso**
```
/pj [texto]
```

Este comando se usa para hacer una tirada tradicional de creación de personajes. Se lanzan cuatro dados de seis caras y se quita el de menor valor. El comando es el equivalente a hacer `/repite 6 4d6-L`.

En la respuesta se pueden ver las tiradas unitarias y el valor total (la suma de los tres resultados más altos). El texto será ignorado.

Una respuesta tipo de este comando sería:
```
4d6-L[2 2 3 4] = 9
4d6-L[5 1 3 4] = 12
4d6-L[6 1 5 6] = 17
4d6-L[6 2 2 3] = 11
4d6-L[6 3 1 3] = 12
4d6-L[1 4 6 1] = 11
```

## /cth

**uso**
```
/cth objetivo [texto]
```

Este comando se usa para hacer tiradas de habilidad basadas en d100. Si el resultado es menor o igual al objetivo, es un `éxito`. Si es mayor se considera `fallo`. Si además de éxito el resultado es menor a la mitad del objetivo se considera un éxito `difícil`. Si el resultado es menor a un quinto del objetivo, el éxito se considera `crítico`.

Por ejemplo, con una tirada `/cth 50` podrían darse los siguientes resultados: `Fallo [78]`, `Éxito (normal) 39`, `Éxito (difícil) 25` o `Éxito (crítico) 7`. El resultado del bot siempre dará el grado de éxito o fallo, junto al resultado de la tirada de un dado de 100 caras. El texto será ignorado.