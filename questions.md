# Preguntas — Arquitectura en Capas

## 1. ¿Qué es un controlador y de qué se encarga?

Un controlador es la capa que recibe las peticiones HTTP de los clientes y devuelve las respuestas correspondientes.

## 2. ¿Qué responsabilidad tiene la capa de servicio?

La capa de servicio contiene la lógica de negocio de la aplicación y coordina el flujo entre el controlador y el repositorio.

## 3. ¿Qué hace el repositorio y de qué se encarga?

El repositorio se encarga de acceder a la base de datos para guardar, consultar, actualizar o eliminar información.

## 4. ¿Qué es una entidad y a qué se mapea en la base de datos?

Una entidad es una clase que representa una tabla de la base de datos. Cada objeto de la entidad corresponde a un registro de esa tabla.

## 5. ¿Para qué sirve un DTO y por qué no devolvemos la entidad directamente?

Un DTO sirve para transportar datos entre capas. Se utiliza para controlar qué información entra y sale de la API sin exponer directamente la entidad.

## 6. ¿Cuál es la diferencia entre un Request y un Response?

Un Request representa los datos que recibe la API, mientras que un Response representa los datos que devuelve la API al cliente.

## 7. ¿Por qué separamos la aplicación en capas? Menciona una ventaja.

La separación en capas mejora la organización del código y facilita su mantenimiento, reutilización y escalabilidad.

## 8. ¿Qué anotación se usa para marcar un controlador REST? ¿Y un servicio?

Para un controlador REST se utiliza @RestController y para un servicio se utiliza @Service.

## 9. ¿Qué hace @RequestBody en un endpoint?

@RequestBody permite recibir los datos enviados en el cuerpo de una petición HTTP y convertirlos en un objeto de Kotlin.

## 10. ¿Cuál es el flujo que sigue un request desde que llega hasta que se guarda en la base de datos?

El request llega al Controller, luego se envía al Service para aplicar la lógica de negocio, después pasa al Repository para guardar los datos en la base de datos y finalmente se devuelve una respuesta al cliente.
