Esta guía define los lineamientos de estilo y buenas prácticas de codificación para el desarrollo del proyecto **ChronoView**. Su objetivo es garantizar un código consistente, legible, mantenible y fácil de entender, independientemente del desarrollador que lo escriba.



Las reglas aquí descritas corresponden a una primera versión y podrán ampliarse o ajustarse conforme se definan nuevos estándares durante el desarrollo del proyecto y en las sesiones del curso.



---



## Principios generales



•⁠  ⁠El código debe priorizar la *claridad sobre la optimización prematura*.

•⁠  ⁠Todo el código debe ser *fácil de leer y comprender* por cualquier integrante del equipo.

•⁠  ⁠Se debe mantener *consistencia* en el estilo a lo largo de todo el proyecto.

•⁠  ⁠Las buenas prácticas deben aplicarse de forma uniforme tanto en *JavaScript* como en los *componentes Vue*.



---



## Convenciones de nombres

## Uso de comentarios en el código



•⁠  ⁠Los comentarios deben explicar el *por qué* de una decisión, no lo obvio.

•⁠  ⁠Deben ser claros, concisos y escritos en *español*.

•⁠  ⁠Se evitarán comentarios redundantes o innecesarios.

•⁠  ⁠No se permitirá código comentado que ya no esté en uso.



*Ejemplo:*



⁠` js`

`// Se reinicia el contador para evitar inconsistencias al cambiar de tarea`

`resetTimer();`







## Organización y estructura del código



- Cada archivo debe tener una **responsabilidad clara**.

- Se debe evitar mezclar **lógica de negocio** con **lógica de presentación**.

- Las funciones deben cumplir una **única responsabilidad**.

- El código duplicado debe evitarse mediante **reutilización**.





## Organización y estructura del proyecto



El proyecto debe mantener una estructura clara y ordenada, facilitando la navegación y el mantenimiento del código.



### Principios generales del proyecto



- Separar **componentes**, **vistas** y **lógica de negocio**.

- Mantener **nombres de carpetas descriptivos**.

### Uso de camelCase



Se utilizará **camelCase** para:



- Variables  

- Funciones  

- Métodos  

- Propiedades de objetos  

- Variables reactivas  



**Ejemplo:**



` ⁠js`

`let totalTimeSpent;`

`function startTimer()`