El Girosensor es un sensor digital que detecta el movimiento de rotación en un eje simple. Si rota el Girosensor en la dirección que indican las flechas que se encuentran en la caja del sensor, este puede detectar la razón de rotación en grados por segundo. (El sensor puede medir una razón de giro máxima de 440 grados por segundo.) Entonces, puede utilizar la razón de rotación para detectar, por ejemplo, si gira una parte del robot o si el robot se cae.
Además, el Girosensor registra el ángulo de rotación total en grados. Puede utilizar este ángulo de rotación para detectar, por ejemplo, cuánto ha girado su robot. Esta función le permite programar giros (sobre el eje que está midiendo el Girosensor) con una exactitud de +/- 3 grados en un giro de 90 grados.
Nota: El sensor debe estar totalmente quieto mientras se conecta al Bloque EV3. Si el Girosensor está conectado a un robot, el robot debe mantenerse quieto en su posición inicial mientras se conecta al Bloque EV3.
El Girosensor es un sensor digital que detecta el movimiento de rotación en un eje simple. Si rota el Girosensor en la dirección que indican las flechas que se encuentran en la caja del sensor, este puede detectar la razón de rotación en grados por segundo.
¿Cómo funciona el sensor giroscopio?
Los sensores giroscopios son dispositivos que detectan la velocidad angular, el cambio en el ángulo rotacional por unidad de tiempo. La velocidad angular generalmente se expresa en grados sobre segundos.
Precio en amazon: aprox 67 dolares.
Se programa en Lego Mindstroms EV3, con bloques. Ej:
ELIJA EL PUERTO DEL SENSOR Y EL MODO
Selector de puerto
 Selector del modo
 Entradas
 Salidas
Use el Selector de puerto en la parte superior del bloque para asegurarse de que el número del puerto del sensor (1, 2, 3 o 4) coincida con el puerto en el Bloque EV3 al cual está conectado el Girosensor.
Use el Selector del modo para seleccionar el modo para el bloque. Las entradas y salidas disponibles cambiarán según el modo.
MODOS
Medida: Ángulo
El modo Medida: Ángulo muestra el ángulo de rotación en Ángulo. El ángulo se mide en relación a la última vez que se reinició el sensor. Utilice el modo Reiniciar para reiniciar el ángulo a 0.
Medida: Frecuencia
El modo Medida: Intensidad de la luz reflejada muestra la intensidad de la luz en Luz."
Consulte el ejemplo de programación 2 en Utilizar el Girosensor.
Medida: Ángulo y razón
El modo Medida: Ángulo y razón muestra el ángulo de rotación en Ángulo y la razón de rotación en Frecuencia.
Comparar: Ángulo
El modo Comparar: Ángulo compara el ángulo de rotación al Valor del límite utilizando el Tipo de Comparación seleccionado. El resultado Verdadero/Falso se muestra en Comparar resultado y el ángulo de rotación se muestra en Ángulo.
Comparar: Frecuencia
El modo Comparar: Frecuencia compara la razón de rotación al Valor del límite utilizando el Tipo de Comparación seleccionado. El resultado Verdadero/Falso se muestra en Comparar resultado y la razón de rotación se muestra en Frecuencia.
Reiniciar El modo Reiniciar reinicia el ángulo de rotación del sensor a 0 (cero). Las mediciones del ángulo de rotación miden el movimiento en relación a la última vez que se reinició el sensor.
Consejos y trucos
El ángulo de rotación se computa al agregar repetidamente lecturas de razón de rotación en un período de tiempo. Algunas inexactitudes en la razón de rotación se acumularán a lo largo del tiempo y harán que el ángulo de rotación se "desvíe". Reiniciar el ángulo de rotación a 0 borra los errores y define un nuevo punto de inicio para las mediciones de ángulo futuras.
ENTRADAS Y SALIDAS
Las entradas disponibles para el bloque Girosensor dependerán del modo que se seleccione. Puede ingresar los valores de entrada directamente en el bloque. De manera alternativa, los valores de entrada pueden suministrarse a través de Cables de datos desde las salidas de los otros bloques de programación.
Comparar tipo	Numérico	
Entre 0 y 5	
0: = (Igual a)
1: ≠ (No es igual a)
2: > (Mayor que)
3: ≥ (Mayor o igual que)
4: < (Menor que)
5: ≤ (Menor o igual que)
Valor del límite	Numérico	Cualquier número	Valor con el cual comparar los datos del sensor
Las salidas disponibles dependerán del modo seleccionado. Para usar una salida, utilice un Cable de datos para conectarla a otro Bloque de programación.
Salida	Tipo	Notas
Ángulo	Numérico	Ángulo de rotación en grados.
Medido desde el último reinicio.
Reiniciar con el modo Reiniciar.
Frecuencia	Numérico	Razón de rotación en grados por segundo.
Comparar resultado	Lógico	Resultado Verdadero/Falso de un modo Comparar.
Girosensor
Enlaces rápidos
Elija el Puerto del sensor y el Modo
Entradas y salidas
Imagenes del Sensor:
  
