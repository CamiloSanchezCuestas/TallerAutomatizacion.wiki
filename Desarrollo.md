# Diseño, Implementación y Validación

## Lógica de control
El sistema de monitoreo se basa en un **circuito lógico combinacional** que define el comportamiento de bombas, válvulas y alarmas según los niveles del tanque químico.  

*(Aquí se inserta el diagrama lógico y/o ladder diagram que se usó tanto en CODESYS como en OPENPLC)*  

## Implementación en CODESYS
En **CODESYS** se desarrolló el **HMI (Human-Machine Interface)** que permite visualizar gráficamente el tanque, los niveles de líquido y las salidas de control.  
- Se configuraron las señales de entrada y salida.  
- Se implementó la lógica según el diagrama.  
- Se probó la simulación en entorno virtual.  

*(Espacio para capturas del HMI en CODESYS)*  

## Validación en OPENPLC
La misma lógica fue implementada en **OPENPLC**, que permitió conectar el sistema con hardware real para validar el comportamiento.  
- Se cargó el programa generado en OPENPLC.  
- Se conectaron los sensores y actuadores disponibles.  
- Se ejecutaron pruebas de validación.  

*(Espacio para fotos del montaje y capturas de OPENPLC funcionando)*  
