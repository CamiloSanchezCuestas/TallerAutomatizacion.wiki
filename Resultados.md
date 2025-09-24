# Resultados y Conclusiones

El desarrollo realizado permitió validar de manera completa el diseño planteado desde la simulación hasta su implementación física. En primer lugar, la lógica en **OpenPLC** se estructuró con base en los requisitos de control del tanque, integrando los estados de nivel (vacío, bajo, correcto, alto) y contemplando además la condición de error mediante un relay adicional. Esta lógica se simuló con éxito, comprobando que las transiciones y salidas se ejecutaban de acuerdo con lo esperado.

Posteriormente, la validación en hardware se realizó con un **Arduino UNO R3**, en donde se replicó el mismo esquema de entradas y salidas definido en el software. Gracias al uso de la protoboard, un DIP switch y LEDs, fue posible observar de manera tangible la respuesta del sistema ante cada condición de operación. Las pruebas demostraron que el sistema respondía fielmente a los cambios en las entradas, confirmando que la traducción entre el entorno de simulación y el montaje real fue consistente.

En términos de resultados, se alcanzó el objetivo de implementar un sistema funcional de control de nivel de líquidos en un tanque. Se comprobó que la lógica ladder diseñada era robusta y que podía ejecutarse sin inconvenientes en un dispositivo físico de bajo costo como lo es el Arduino UNO R3. Esto refleja la **portabilidad** de las soluciones desarrolladas en OpenPLC hacia hardware real, lo que abre la posibilidad de ampliar el proyecto a entornos más complejos o industriales en un futuro.

Las conclusiones principales de este trabajo son:

1. La lógica desarrollada en OpenPLC no solo fue válida en la simulación, sino que también pudo trasladarse a un entorno físico sin necesidad de realizar modificaciones significativas.  
2. La integración del relay adicional para el estado de error garantizó que el sistema contemplara escenarios excepcionales, reforzando la confiabilidad del diseño.  
3. El proceso de cableado y montaje en protoboard evidenció la importancia de una planeación cuidadosa en la asignación de direcciones físicas y en la documentación del proyecto, ya que esto evitó errores en la validación final.  
4. Se demostró que un montaje sencillo con recursos limitados puede servir como plataforma de pruebas efectiva para validar sistemas de control, lo cual es especialmente útil en contextos educativos y de prototipado.  

En conclusión, el proyecto cumplió con todos los objetivos trazados inicialmente: se diseñó, se implementó y se validó un sistema de control de nivel de líquidos, garantizando la funcionalidad tanto en simulación como en hardware real. El trabajo realizado no solo refuerza los conocimientos en lógica de control y programación de PLCs, sino que también demuestra el valor de las herramientas de código abierto como OpenPLC para el desarrollo de aplicaciones prácticas y escalables.

