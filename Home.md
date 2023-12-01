#Python
## Ingreso de datos por teclado en Python
### En Python, se puede ingresar datos por teclado utilizando la función input() 
### input("Ingresa tu nombre: ") solicita al usuario que ingrese su nombre y almacena el resultado en la variable nombre. Luego, se imprime un saludo utilizando ese nombre. Después, se utiliza input("Ingresa tu edad: ") para obtener la edad del usuario como una cadena de texto. Para realizar operaciones numéricas con la edad, es necesario convertir la cadena a un número entero utilizando la función int(), como se muestra en el ejemplo.
### Es importante destacar que input() siempre devuelve una cadena de texto, por lo que si necesitas trabajar con otros tipos de datos (como números), debes realizar la conversión correspondiente. También ten en cuenta que la función input() detendrá la ejecución del programa hasta que el usuario ingrese datos y presione "Enter"
###  Solicitar al usuario que ingrese un dato
dato_ingresado = input("Ingresa un dato: ")

###  Imprimir el dato ingresado
print("Has ingresado:", dato_ingresado)

## Condicionales en Python y ciclo while en Python
### En Python, los condicionales y el ciclo while son estructuras fundamentales que te permiten controlar el flujo de ejecución de un programa.
 edad = int(input("Ingresa tu edad: "))

if edad < 18:
    print("Eres menor de edad.")
elif 18 <= edad < 65:
    print("Eres adulto.")
else:
    print("Eres un adulto mayor.")

En este ejemplo, se usa if, elif (else if) y else para evaluar diferentes condiciones basadas en la edad ingresada por el usuario
### Este ejemplo utiliza un ciclo while para imprimir el valor del contador mientras sea menor que 5. La línea contador += 1 incrementa el contador en cada iteración.

### Recuerda que el ciclo while continuará ejecutándose mientras la condición especificada sea verdadera. Es importante asegurarse de que la condición cambie en algún momento para evitar un bucle infinito

contador = 0

while contador < 5:
    print("Contador:", contador)
    contador += 1  # Aumentar el contador en cada iteración

print("¡Ciclo while completado!")
