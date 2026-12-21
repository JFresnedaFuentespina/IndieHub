# IndieHub

IndieHub es una plataforma web para publicar, descubrir y distribuir videojuegos independientes. El proyecto busca ofrecer a pequeños desarrolladores un espacio donde puedan dar visibilidad a sus juegos y permitir que los jugadores consulten un catálogo y accedan a los títulos desde un único lugar.

> **Estado del proyecto:** en desarrollo. Este README recoge el alcance y las decisiones técnicas actuales del dossier. La integración completa de MinIO y la ejecución de builds WebGL todavía deben validarse.

## Objetivos

- Facilitar que los desarrolladores publiquen y gestionen sus propios videojuegos.
- Ofrecer un catálogo público para descubrir juegos y consultar sus características.
- Permitir la descarga de los archivos publicados.
- Permitir la ejecución en el navegador de los juegos que incluyan una build web compatible con WebGL.

## Funcionalidades del MVP

### F1. Usuarios y publicación de videojuegos
- Registro e inicio de sesión.
- Creación, edición y eliminación de publicaciones propias.
- Gestión de la ficha del videojuego.
- Incorporación de información, imágenes y archivos.

### F2. Catálogo y consulta
- Catálogo público accesible sin iniciar sesión.
- Búsqueda por nombre y filtros básicos.
- Ficha informativa de cada videojuego.

### F3. Acceso y distribución
- Descarga de los archivos de los videojuegos.
- Ejecución desde el navegador de las builds WebGL compatibles, condicionada a superar las pruebas técnicas.

Un mismo usuario podrá consultar el catálogo como jugador y gestionar publicaciones como desarrollador. No será necesario disponer de una cuenta para explorar el catálogo o acceder a los juegos.

## Tecnologías previstas

| Tecnología | Uso |
|---|---|
| Java + Spring Boot | Backend, lógica de negocio, autenticación y operaciones de la aplicación. |
| React | Interfaces web de registro, publicación, catálogo y consulta. |
| MySQL | Persistencia de usuarios, videojuegos, publicaciones y referencias a los archivos. |
| MinIO | Almacenamiento de objetos para ZIP, imágenes y builds WebGL. |
| Git | Control de versiones y coordinación del desarrollo. |

**Almacenamiento:** MinIO es la solución prevista para almacenar los archivos de los videojuegos, separándolos de la base de datos. MySQL conservará los metadatos y las referencias necesarias para localizar cada objeto. La conexión entre Spring Boot y MinIO, así como las operaciones de subida y descarga, están pendientes de validación práctica.

Si MinIO o el almacenamiento propio no resultan adecuados, se revisarán alternativas compatibles con S3. El dossier también contempla Cloudflare R2 como posible alternativa.

## Gestión de archivos y videojuegos WebGL

- Inicialmente, las publicaciones de videojuegos se realizarán mediante archivos `.zip`.
- La plataforma deberá validar el tamaño, el formato y el contenido de los archivos antes de aceptarlos.
- Para las builds web, se plantea exigir que `index.html` esté en la raíz del ZIP.
- El desarrollador deberá proporcionar una build compatible con WebGL. IndieHub no convertirá automáticamente juegos de otras plataformas a WebGL.
- Las builds comprimidas deberán servirse con las cabeceras HTTP adecuadas (`Content-Encoding`) para que el navegador pueda interpretarlas.
- Se estudiará el uso de Unity Decompression Fallback para builds que lo necesiten.
- Los límites definitivos de tamaño y cantidad de archivos todavía deben establecerse mediante pruebas.

La ejecución WebGL forma parte del alcance previsto, pero depende de la compatibilidad de las builds y de que el servidor pueda distribuir correctamente todos sus recursos.

## Arquitectura general

La aplicación se organiza en tres partes principales:

1. **Frontend (React):** presenta las interfaces y se comunica con el backend.
2. **Backend (Spring Boot):** gestiona usuarios, autenticación, publicaciones, catálogo y operaciones con archivos.
3. **Persistencia y almacenamiento:**
   - **MySQL:** datos estructurados y referencias a los archivos.
   - **MinIO:** archivos ZIP, imágenes y builds WebGL.

Los archivos binarios se almacenarán fuera de MySQL. La base de datos mantendrá sus metadatos y referencias para que el backend pueda gestionarlos.

## Alcance

### Incluido en el MVP
- Registro e inicio de sesión.
- Publicación y gestión de videojuegos propios.
- Catálogo público, búsqueda y filtros básicos.
- Fichas informativas.
- Descarga de videojuegos.
- Ejecución de builds WebGL compatibles, si la prueba de viabilidad es satisfactoria.

### Posibles mejoras futuras
- Valoraciones y comentarios.
- Favoritos.
- Estadísticas de visitas.
- Perfiles personalizables.
- Recomendaciones personalizadas.
- Gestión avanzada de versiones.

### Fuera del alcance actual
- Venta de videojuegos y pasarelas de pago.
- Aplicación de escritorio propia.
- Streaming remoto de videojuegos.
- Gestor avanzado de descargas.
- Sincronización del progreso entre dispositivos.

## Plan de desarrollo

| Fase | Trabajo principal | Resultado esperado |
|---|---|---|
| 1. Análisis y diseño | Modelo de datos, flujos y decisiones técnicas. | Diseño inicial documentado. |
| 2. Base técnica y usuarios | Spring Boot, conexión MySQL, registro, login y roles. | Sistema básico de usuarios funcional. |
| 3. Publicación y archivos | Formularios, subida de imágenes y ZIP, validación y gestión de publicaciones. | Publicación de prueba creada, editada y eliminada. |
| 4. Catálogo y fichas | Listado público, búsqueda, filtros y fichas. | Visitante encuentra y consulta un juego sin cuenta. |
| 5. Descarga | Endpoint y descarga de archivos. | Archivo descargado íntegro. |
| 6. Ejecución WebGL | Extracción, distribución con cabeceras adecuadas y página de juego aislada. | Build de prueba ejecutada en navegadores compatibles. |
| 7. Pruebas y documentación | Validación de calidad, corrección de incidencias y actualización documental. | MVP probado y documentado. |

La fase de ejecución WebGL está condicionada a la prueba de viabilidad. Si no se puede completar o no hay tiempo suficiente, el MVP mantendrá las funcionalidades anteriores, incluida la descarga.

## Prueba técnica inicial de MinIO

Antes de dar por validada la integración, se realizarán estas comprobaciones:

1. Crear un proyecto básico con Spring Boot.
2. Configurar una instancia de MinIO y comprobar la conexión desde el backend.
3. Subir un archivo ZIP de prueba desde la aplicación.
4. Guardar en MySQL los metadatos del archivo y su referencia en MinIO.
5. Recuperar el archivo y comprobar que se descarga correctamente.
6. Comparar el archivo recuperado con el original para verificar su integridad.
7. Probar una build WebGL de ejemplo desde el navegador.

La integración completa del frontend, Spring Boot, MySQL y MinIO se considera pendiente hasta superar estas pruebas.

## Criterios de calidad

- **Usabilidad:** publicación sencilla y navegación clara.
- **Seguridad:** protección de cuentas y operaciones privadas; cada desarrollador solo debe gestionar sus publicaciones.
- **Rendimiento:** carga adecuada del catálogo y acceso razonable a los archivos.
- **Compatibilidad:** funcionamiento en navegadores actuales y ejecución de las builds probadas.
- **Integridad:** los archivos recuperados deben coincidir con los originales.
- **Mantenimiento:** código y documentación organizados para facilitar futuras ampliaciones.

## Estructura prevista del repositorio

```text
IndieHub/
├── README.md
├── context/
│   ├── 01-projecte.md
│   ├── 02-necessitats.md
│   ├── 03-oportunitats.md
│   ├── 04-usuaris.md
│   ├── 05-mvp.md
│   ├── 06-abast.md
│   ├── 07-caracteristiques.md
│   └── 08-decisions.md
└── docs/
    └── dossier-IndieHub.pdf
```

La estructura de carpetas de la aplicación y las instrucciones de instalación se completarán cuando queden implementados y configurados los componentes del proyecto.

## Puesta en marcha

**Pendiente de documentar.** En esta fase todavía no se han cerrado los archivos de configuración, las variables de entorno, los puertos ni el procedimiento definitivo de despliegue. Se añadirán aquí cuando estén definidos y probados.

No se deben guardar contraseñas, claves de acceso ni otros secretos en el repositorio. La configuración sensible se gestionará mediante variables de entorno o un archivo local excluido del control de versiones.

## Documentación del proyecto

- `docs/dossier-IndieHub.pdf`: dossier académico con el análisis, diseño y viabilidad.
- `context/`: documentos de contexto con requisitos, usuarios, MVP, alcance y decisiones técnicas.
- `README.md`: presentación general, tecnologías, estado y guía del proyecto.

## Equipo

- Jesús Fresneda Fuentespina
- Frank Silva
