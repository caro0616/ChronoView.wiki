
## <span style="color:#FF69B4;">Página principal(hexadecimal)</span

**CronoView** es una aplicación web **SPA** desarrollada en **Vue.js 3** para la gestión y seguimiento del tiempo. Permite a los usuarios:

- Crear tareas personalizadas  
- Medir el tiempo dedicado mediante contadores (inicio / pausa)  
- Visualizar estadísticas con gráficos  
- Definir metas semanales o mensuales  

Su objetivo es ayudar a comprender de forma clara y objetiva en qué se invierte el tiempo diario.

---

## Integrantes

- **Leidy Carolina Obando Figueroa**
- **Diego Eduardo Chourio García**

**Curso:** Ingeniería de Software para Aplicaciones Web  
**Universidad:** EAFIT  
**Profesor:** Daniel Correa Botero

---

## Enlaces

- [Entregable](https://github.com/caro0616/ChronoView/wiki/Entregable)
- [Guía de estilo de programación](https://github.com/caro0616/ChronoView/wiki/Guía-de-estilo-de-programación)
- [Reglas de programación](https://github.com/caro0616/ChronoView/wiki/Reglas-de-programación)
- [Pantallazos](https://github.com/caro0616/ChronoView/wiki/Pantallazo)

---

## Entregable

### Modelo verbal definitivo

El proyecto consiste en el desarrollo de una aplicación web de gestión y seguimiento del tiempo cuyo objetivo principal es ayudar a las personas a comprender de manera clara y objetiva en qué invierten su tiempo diario.

La aplicación permite crear tareas personalizadas y registrar el tiempo dedicado a cada una mediante contadores de inicio y pausa.

Incluye la visualización de estadísticas a través de gráficos (por ejemplo, gráficos circulares) para mostrar la distribución del tiempo por tarea, y un sistema de metas semanales o mensuales que fomenta la planificación y la conciencia del uso del tiempo.

---

## Alcance del proyecto

### Funcionalidades incluidas

- Registro y autenticación de usuarios  
- Creación, edición y eliminación de tareas  
- Seguimiento del tiempo mediante contadores  
- Almacenamiento del historial de tiempo por tarea  
- Visualización de estadísticas personales con gráficos  
- Configuración de metas semanales y mensuales  
- Roles de usuario (usuario estándar y administrador)  
- Panel de administración para la gestión de usuarios  

### Fuera de alcance

- Integraciones externas  
- Seguimiento automático del tiempo  
- Inteligencia artificial avanzada  

---

## Actores involucrados

- **Usuario estándar:** registra tareas, mide el tiempo, consulta estadísticas y define metas  
- **Administrador:** gestiona usuarios y supervisa el uso de la plataforma  
- **Desarrollador:** diseña, implementa, prueba y mantiene la aplicación  

---

## Beneficios de la propuesta

- Mayor conciencia sobre el uso del tiempo  
- Identificación de hábitos y desperdicios de tiempo  
- Mejora de la organización personal o académica  
- Accesibilidad multiplataforma al ser una aplicación web  

---

## Diagramas

- **Diagrama de clases:** define entidades como `Usuario`, `Tarea`, `RegistroTiempo` y `Meta`  
- **Diagrama de arquitectura:** SPA en Vue.js con capas de vistas, componentes reutilizables, servicios y persistencia en **LocalStorage**  

---

## Guía de estilo de programación

### Estándares generales

- Lenguaje: **JavaScript (ES6+)** con **Vue 3**  
- Componentes como **Single File Components (SFC)**  
- Nombres en `camelCase` para variables y métodos  
- Nombres en `PascalCase` para componentes  
- Indentación de **2 espacios**  

### Linter

- Uso de **ESLint** con configuración recomendada para Vue  
- Ejecutar el linter antes de cada commit  
- No se permiten *warnings* ni errores en el build  

### Estructura de carpetas

```txt
/src
 ├── views        # Vistas asociadas a rutas
 ├── components   # Componentes reutilizables
 ├── services     # Lógica de acceso a datos (LocalStorage)
 └── router       # Definición de rutas
