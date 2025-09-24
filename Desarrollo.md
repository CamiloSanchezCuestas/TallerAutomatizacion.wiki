# Diseño, Implementación y Validación

Para el diseño del sistema se utilizó **CODESYS**, donde se desarrolló el diagrama en Ladder y se construyó una visualización que permite simular el comportamiento del sistema con botones y luces indicadoras.

Antes de realizar el diagrama Ladder, se construyó una **tabla de verdad** que define la relación entre los sensores de nivel (B1, B2, B3) y las salidas del sistema (H1–H5). Esta tabla permitió organizar los estados posibles del tanque, identificar las condiciones normales de operación y separar los casos de error. De esta forma, se garantizó que el diseño posterior en Ladder siguiera una lógica coherente y completa.

![Imagen de WhatsApp 2025-09-24 a las 10 36 56_1f4262da](https://github.com/user-attachments/assets/6e5adeec-58a3-411b-926d-dfb5c454835e)  
**Figura 0.** Tabla de verdad utilizada como base para el diseño del sistema.

El diseño en Ladder define los diferentes estados del tanque a partir de las señales de los sensores (B1, B2, B3) y las condiciones de error (H5). Se estructuró en dos partes principales:

1. **Gestión de errores:**  
En la parte inferior del programa se definieron todos los casos de error en ramas paralelas. Esto asegura que, independientemente del estado de los sensores, si se cumple alguna condición de fallo se activa la señal H5 (Error).

2. **Secuencia escalonada de llenado:**  
En la parte superior se diseñó el comportamiento normal del sistema.  
* Si B1 está encendido, B2 apagado y no existe error (H5 = 0), se activa la salida H2 (Nivel demasiado bajo).  
* Si B1 y B2 están encendidos, pero B3 apagado y no existe error, se activa la salida H1 (Nivel correcto).  
* Si B1, B2 y B3 están encendidos y no existe error, se activa H3 (Nivel demasiado alto).  
* Si B1 está apagado y no hay error, se activa H4 (Tanque vacío).  

Este diseño escalonado asegura que el sistema no pueda avanzar de un nivel al siguiente sin cumplir el orden lógico correcto. Además, incluye un botón de inicio (**Start**) que habilita todo el proceso: si está apagado, ninguna condición del sistema se ejecuta.

### Diagrama Ladder en CODESYS
![Wiki1](https://github.com/user-attachments/assets/db3357d1-3c25-4a00-a93a-1c3eddca55e4)  
**Figura 1.** Diagrama Ladder en CODESYS.

### Visualización en CODESYS
La visualización permite interactuar con el sistema usando botones para simular los sensores (B1, B2, B3) y luces indicadoras para mostrar el estado del tanque y los errores detectados.  

![Wiki2](https://github.com/user-attachments/assets/ecc1e925-e62b-4a93-bb7f-e05aba3053bd)  
**Figura 2.** Visualización de botones y bombillos en CODESYS.


### Implementación en OpenPLC

Posteriormente, se trasladó la lógica desarrollada en CODESYS hacia OpenPLC, manteniendo la misma estructura escalonada del sistema. Existen varias diferencias respecto a la lógica desarrollada en CODESYS. Una de ellas es la inclusión de un relay adicional para el error (relayH5), el cual permite controlar de forma independiente la señal de fallo (H5). La otra consiste en que al no contar con 4 salidas para el Arduino, al no poder asignar una salida independiente para la señal de fallo (H5), lo que se hace en ese caso es que cuando se presenta un caso de error, se **apagan** todos los LEDs para exponer que se presentó un caso de error.

Además, OpenPLC requiere asignar direcciones físicas a las entradas y salidas, lo que se realiza en la columna Location. Para este caso, se trabajó con un Arduino UNO R3 como dispositivo objetivo, siguiendo las pautas de direccionamiento descritas en la documentación oficial de OpenPLC:
[OpenPLC – Physical Addressing](https://autonomylogic.com/docs/2-4-physical-addressing).

En la siguiente imagen se observa tanto la tabla de asignaciones de variables como el diagrama Ladder implementado en OpenPLC:
<img width="1166" height="557" alt="OPENPLC foto" src="https://github.com/user-attachments/assets/89ee51b0-6b23-41e7-aae5-4d0143b00f2c" />
Figura 3. Asignación de entradas/salidas y lógica en OpenPLC.

### Validación con dispositivos reales

Para comprobar el correcto funcionamiento del desarrollo, se realizó el montaje en un **Arduino UNO R3** utilizando una protoboard, un DIP switch para simular los sensores de nivel y LEDs para representar las salidas. El cableado se hizo siguiendo las direcciones físicas asignadas previamente en OpenPLC, cuidando cada conexión para evitar errores en la prueba.

Una vez terminado el montaje, se cargó en el Arduino el programa generado en OpenPLC con la lógica ladder diseñada previamente. De esta forma, el hardware replicó el comportamiento esperado en la simulación.

Finalmente, se realizaron diferentes pruebas activando y desactivando las entradas desde el DIP switch. Se verificó que los LEDs respondieran correctamente en cada escenario: tanque vacío, nivel bajo, nivel correcto, nivel alto y condición de error (todos los LEDs apagados). Con esto se confirmó que la lógica funciona de manera adecuada no solo en el entorno de simulación, sino también en la implementación física.

![MONTAJE1](https://github.com/user-attachments/assets/7a4ff127-59f3-46fa-9b41-fd9da43efd69)

**Figura 4.** Montaje realizado en protoboard antes de la validación.

![MONTAJE2](https://github.com/user-attachments/assets/d0205719-77c8-4920-8f60-fc888a688022)

**Figura 5.** Montaje en funcionamiento con las salidas activas según las pruebas.


