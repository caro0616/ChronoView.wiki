#  Reglas de Programación — Proyecto ChronoView

Esta página define las **reglas esenciales de programación** que deben cumplirse durante el desarrollo del proyecto **ChronoView**, una aplicación SPA desarrollada con **Vue.js**.

El objetivo de estas reglas es garantizar una arquitectura clara, un desarrollo ordenado y un código mantenible durante todo el ciclo de vida del proyecto.

>  **Nota:**  
> Si algún integrante del equipo realiza un *push* que no cumpla con las reglas aquí definidas (o en las páginas anteriores del proyecto), deberá remitirse a esta documentación para realizar las correcciones correspondientes.

---

## 1. Reglas Generales

- Todo el código debe mantener una estructura clara y coherente.
- Se debe utilizar **inglés** para nombres de variables, funciones, componentes y archivos.
- No se permite código muerto ni código comentado innecesariamente.
- Cada función o método debe cumplir **una única responsabilidad**.
- Se deben evitar valores hardcodeados; usar constantes o configuración cuando aplique.
- El proyecto debe compilar sin errores antes de realizar cualquier *push*.

---

## 2. Reglas para Rutas (Vue Router)

- Toda ruta debe estar asociada a una vista.
- Las rutas deben definirse únicamente en el archivo de configuración del router.
- Cada ruta debe incluir:
  - `path`
  - `name`
  - `component`
- Los nombres de las rutas deben ser descriptivos y estar en inglés.
- Las rutas protegidas deben implementar mecanismos de autenticación cuando aplique.
- No se permite lógica de negocio dentro del archivo de rutas.

---

## 3. Reglas para Vistas

- Toda vista debe definirse como un **Single File Component (SFC)**.
- Las vistas deben ubicarse exclusivamente en la carpeta `/views`.
- Una vista representa una pantalla completa de la aplicación.
- Las vistas no deben contener lógica de negocio compleja.
- El acceso a datos debe realizarse mediante servicios.
- El nombre de las vistas debe finalizar con `View.vue`.

**Ejemplos:**
- `DashboardView.vue`
- `LoginView.vue`

---

## 4. Reglas para Componentes

- Los componentes deben ser reutilizables.
- Todos los componentes deben ubicarse en la carpeta `/components`.
- Los componentes no deben:
  - Manejar navegación
  - Realizar llamadas directas a APIs
- Los datos deben recibirse mediante **props**.
- Los eventos deben emitirse usando `emit`.
- El nombre de los componentes debe utilizar **PascalCase**.

**Ejemplos:**
- `TaskCard.vue`
- `TimeCounter.vue`

---

## 5. Reglas para Servicios

- Toda comunicación con el backend debe realizarse a través de servicios.
- Los servicios deben ubicarse en la carpeta `/services`.
- No se permiten llamadas HTTP directas desde:
  - Vistas
  - Componentes
- Cada servicio debe agrupar funcionalidades relacionadas.
- Los métodos de los servicios deben retornar valores claros y controlados.

---

## 6. Reglas para Manejo de Estado

- El estado compartido debe centralizarse en el sistema de gestión de estado.
- No se debe duplicar estado innecesariamente.
- Las modificaciones del estado deben ser claras y controladas.
- El acceso al estado debe realizarse de forma reactiva.

---

## 7. Reglas para Variables de Entorno

- Toda variable de entorno debe definirse en un archivo `.env`.
- Los archivos `.env` no deben subirse al repositorio.
- No se deben hardcodear:
  - URLs
  - Tokens
  - Claves
- Las variables de entorno deben utilizar un prefijo claro.

**Ejemplo:**


---

## 8. Reglas de Tipado y Funciones

- Todos los métodos o funciones deben:
  - Definir claramente sus parámetros
  - Retornar valores explícitos
- No se permiten funciones excesivamente largas.
- Se debe priorizar código legible sobre código complejo.

---

## 9. Reglas de Git y Colaboración

- Todo *commit* debe tener un mensaje claro y descriptivo.
- No se permite realizar *push* a ramas protegidas.
- El código debe ser revisado antes de integrarse al proyecto.
- Cualquier incumplimiento de estas reglas deberá corregirse antes de continuar el desarrollo.

---

##  Cumplimiento

Estas reglas son de **cumplimiento obligatorio** para todos los integrantes del proyecto **ChronoView**.  
Su objetivo es garantizar un desarrollo ordenado, escalable y profesional.

