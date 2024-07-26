# Herencia y Polimorfismo 
## lenguaje de programación Python
### Herencia
La herencia es un mecanismo que permite crear una nueva clase (clase hija o derivada) basada en una clase existente (clase padre o base). La clase hija hereda atributos y métodos de la clase padre, lo que promueve la reutilización del código y la creación de una jerarquía de clases.

![image](https://github.com/user-attachments/assets/920c1e9d-d69b-4678-b0a8-2f7e24ae7618)

En este ejemplo, Hijo hereda de Padre, lo que significa que Hijo tiene acceso a los métodos y atributos de Padre. Además, Hijo puede definir sus propios métodos y atributos adicionales.
### Polimorfismo
El polimorfismo es la capacidad de diferentes clases para ser tratadas como una instancia de la misma clase a través de una interfaz común. En otras palabras, un mismo método puede funcionar de manera diferente según el objeto que lo esté utilizando. Esto permite escribir código más flexible.

 _"El polimorfismo es una herramienta poderosa que nos permite reutilizar código y hacerlo más genérico. En Python, podemos implementar el polimorfismo a través del uso de clases, herencia y funciones, lo que nos da una gran flexibilidad en nuestro código. Si aún no has experimentado con el polimorfismo en Python, te animo a que lo pruebes y veas cómo puede hacer que tu código sea más flexible y fácil de leer."_

En Python, el polimorfismo se logra principalmente a través de la herencia y la sobre escritura de métodos. Un ejemplo de polimorfismo es el siguiente:

![image](https://github.com/user-attachments/assets/9a06ac3e-0abe-4479-a5dd-541bc3f8d547)

En este ejemplo, reproducir_sonido puede aceptar cualquier objeto que sea una instancia de Animal o de una clase derivada de Animal, y llamará al método hacer_sonido correspondiente. La implementación específica de hacer_sonido depende de la clase del objeto, demostrando así el concepto de polimorfismo.
### Superposición de métodos
La superposición de métodos es una técnica que nos permite modificar el comportamiento de los métodos heredados de la clase padre en la clase hija. Esto se logra al definir un método con el mismo nombre en la clase hija como en la clase padre. Cuando se llama al método en la clase hija, el intérprete de Python buscará la definición del método en la clase hija primero y, si no la encuentra, lo buscará en la clase padre.
### Conclusión
La herencia y el polimorfismo son fundamentales en la programación orientada a objetos. La herencia permite reutilizar y extender el código existente, mientras que el polimorfismo permite que diferentes clases sean utilizadas de manera intercambiable, haciendo que el código sea más flexible y extensible.

## Bibliografia
Apuntes.de. (n.d.). Herencia y polimorfismo en Python: Amplía la flexibilidad de tus clases. Recuperado el 25 de julio de 2024, de https://apuntes.de/python/herencia-y-polimorfismo-en-python-amplia-la-flexibilidad-de-tus-clases/