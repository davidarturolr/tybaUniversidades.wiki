# Tyba Universidades App

Aplicación desarrollada en Flutter que permite visualizar un listado de universidades a partir de una API pública, con diferentes modos de visualización, navegación a detalle y una interfaz pensada para ser clara y funcional.

---

## Descripción general

La aplicación consume un JSON público de universidades y construye una interfaz que permite visualizarlas en lista o grid, navegar al detalle de cada una, cargar datos progresivamente con infinite scroll, y mostrar logos dinámicos cuando están disponibles.

El enfoque principal fue construir una app funcional, organizada y fácil de escalar.

---

## Tecnologías utilizadas

Flutter · Dart · Material Design · HTTP (consumo de API REST)

---

## Estructura del proyecto

El proyecto está organizado en capas para separar responsabilidades. La carpeta `lib` contiene dos grandes módulos: `datos` y `funcionalidades`.

Dentro de `datos` se encuentran los modelos (`universidad.dart`) y los servicios (`servicio_api.dart`), encargados de la comunicación con la API y el parseo del JSON. En `funcionalidades/universidades` están las vistas (`lista_universidades.dart` y `detalle_universidad.dart`) y los widgets reutilizables (`tarjeta_universidad.dart`).

Esta separación permite mantener el código limpio y facilitar futuras mejoras.

<img width="294" height="288" alt="image" src="https://github.com/user-attachments/assets/655d5cc8-e023-4ef8-8a73-2791de0bfc8f" />


---

## Funcionalidades

### Lista y Grid

Se implementaron dos modos de visualización. La vista en lista es más detallada y favorece la lectura rápida usando `ListView.builder`. La vista en grid es más visual y permite ver más elementos en pantalla usando `GridView.builder`. El usuario puede alternar entre ambas con un botón en el `AppBar`.

| Vista de Lista | Vista de Grid |
|:-:|:-:|
| ![Vista de Lista](https://github.com/user-attachments/assets/72fb8ab8-866c-45c9-8c28-09df7a12bd8f) | ![Vista de Grid](https://github.com/user-attachments/assets/9afa0310-fd91-4bb5-953e-ebc2d94e7a06) |

### Scroll infinito *(bono)*

Se implementó carga progresiva sin librerías externas. Primero se cargan los primeros elementos; cuando el usuario llega al final del scroll, se agregan automáticamente los siguientes 20 ítems. Esto mejora el rendimiento al evitar cargar todos los datos de una sola vez.

https://github.com/user-attachments/assets/4fb87435-7b05-4639-8e9e-09ee11a0031f


### Detalle de universidad

Al seleccionar una universidad se navega a una pantalla de detalle usando `Navigator.push`. Esta vista muestra el nombre completo, país, dominios y enlaces web. Desde aquí el usuario puede:

- **Subir una imagen** desde la galería o la cámara para asignarla a la universidad
- **Ingresar el número de estudiantes**, con las validaciones correspondientes


https://github.com/user-attachments/assets/d4748bcb-e5fd-4923-b06d-e6c1b19872a9


### Logos dinámicos *(extra)*

Se enriqueció la experiencia mostrando logos de universidades construyendo la URL a partir de sus dominios usando el servicio Clearbit. Se maneja el error con un fallback visual cuando la imagen no está disponible, garantizando que la UI no se rompa. (esta parte no la pude probar ya que chrome tenia limitaciones en el modo debug así que en al hacer la revision con web se deberia ver un icono de gorro de graduación)



### Branding

Se integró el logo de Tyba en el `AppBar` usando assets locales, para darle un toque de cercanía al proceso.

---

## Demostración de toda la funcionalidad

https://youtu.be/-IL5tUxgkaw


Se puede observar:
- Navegación entre pantallas
- Cambio entre lista y grid
- Funcionamiento del scroll infinito
- Vista de detalle e ingreso de estudiantes

---

## Limitaciones

No fue posible realizar pruebas en dispositivo físico (iPhone) durante el desarrollo final, ya que el trabajo se completó en un entorno con conexión a internet inestable ya que viajé por semana santa y no tenia iOS actualizado y descargarlo se demoraba 5 horas 😔, lo que afectó la configuración de Xcode y la sincronización con el dispositivo.

La aplicación fue validada en entorno web (Chrome) y todas las funcionalidades principales funcionan correctamente. Queda pendiente como mejora futura realizar pruebas en dispositivo real y ajustes específicos de UI para iOS y android.