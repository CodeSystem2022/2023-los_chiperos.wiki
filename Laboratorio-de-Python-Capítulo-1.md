# Manejo de Excepciones

*El manejo de excepciones es una técnica fundamental en programación para gestionar situaciones de error y manejarlas de manera controlada. En Python, una excepción es un objeto que representa un error ocurrido durante la ejecución de un programa. El manejo de excepciones nos permite capturar y manejar estas excepciones de forma adecuada.*

*En Python, las excepciones se manejan utilizando bloques **try** y **except**. El bloque try contiene el código que puede lanzar una excepción, mientras que el bloque except se utiliza para manejar la excepción y proporcionar una respuesta adecuada.*

*Veamos un ejemplo para comprenderlo mejor. Supongamos que queremos dividir dos números y mostrar el resultado, pero nos gustaría manejar la excepción cuando el divisor sea cero, ya que esto causaría un error.*

```python
resultado = None

try:
    a = int(input('Digite el primer número: ')) # Ingresamos el número 5 como primer entrada
    b = int(input('Digite el segundo número: ')) # Ingresamos el número 0 como segunda entrada
    resultado = a/b # Realizamos la división
except ZeroDivisionError as e:
    print(f'ZeroDivisionError - Ocurrió un error: {type(e)}') # Lanzamos la excepción en caso de haber un error
```
*En este ejemplo, el bloque **try** contiene la operación de división. Sin embargo, dado que el divisor es cero, se lanza una excepción **ZeroDivisionError**. En el bloque **except**, capturamos esta excepción específica y mostramos un mensaje de error adecuado.*

*Al ejecutar este código, obtendrás el mensaje de error **Zero Division Error- Ocurrió un error: (mensaje del error)**. De esta manera, hemos manejado la excepción y evitado que el programa se detenga de manera abrupta.*

*Python proporciona diferentes tipos de excepciones incorporadas que se pueden capturar y manejar. Algunas excepciones comunes además de ZeroDivisionError incluyen TypeError (cuando se realiza una operación no válida en tipos de datos), ValueError (cuando se pasa un argumento con un valor no válido) y FileNotFoundError (cuando un archivo no se encuentra).*

**También es posible manejar múltiples excepciones en un solo bloque try-except, para tratar diferentes tipos de errores de manera específica.**

*Así también es importante mencionar que también podemos utilizar un bloque finally opcional, que se ejecutará sin importar si se produjo una excepción o no. Por ejemplo, si tenemos que cerrar un archivo o liberar un recurso, podemos incluir ese código en el bloque finally.*

```python
from NumerosIgualesException import NumerosIgualesException

resultado = None

try:
    a = int(input('Digite el primer número: '))
    b = int(input('Digite el segundo número: '))
    if a == b:
        raise NumerosIgualesException('Son números Iguales')
    resultado = a/b # modificamos
except TypeError as e:
    print(f'TypeError - Ocurrió un error: {type(e)}')
except ZeroDivisionError as e:
    print(f'ZeroDivisionEror - Ocurrió un error: {type(e)}')
except Exception as e:
    print(f'Exception - Ocurrio un error: {type(e)}')
else: # Se ejecuta en caso de que no haya errores
    print('No se arrojó ninguna ecepción')
finally: # Siempre se va a ejecutar
    print('Ejecución de este bloque finally')

print(f'El resultado es: {resultado}')
```

*El manejo adecuado de excepciones nos permite tener un control más preciso sobre los errores y brindar una respuesta adecuada al usuario o al programa en general. Es importante identificar las excepciones relevantes para el código y manejarlas de manera específica para mejorar la robustez y usabilidad de nuestras aplicaciones.*

## **Hemos llegado al final de éste capítulo**

