# 1. Introducción

## 1.1 Propósito
El propósito de este documento es especificar los requisitos del software para el desarrollo de una plataforma web de redes profesionales, cuyo nombre es "ProNet", orientada a conectar a profesionales, permitir la gestión de perfiles laborales, la búsqueda de empleo, y el desarrollo de actividades profesionales en línea. El objetivo de la plataforma es ofrecer una solución completa para el networking y el crecimiento profesional, adaptada a un entorno digital que permita a los usuarios crear y desarrollar conexiones relevantes.

## 1.2 Convenciones del Documento
Este documento sigue una serie de convenciones tipográficas y de formato para asegurar consistencia y claridad en la presentación de los requisitos:

- **Títulos y subtítulos:** Los títulos principales están en negrita y en un tamaño de fuente mayor, mientras que los subtítulos están en un tamaño de fuente menor.
- **Historias de usuario:** Todas las historias de usuario se describen bajo el formato estándar: "Como [rol de usuario], quiero [necesidad] para [meta]".
- **Requisitos funcionales y no funcionales:** Se numeran por separado, siendo los funcionales los primeros en aparecer.
- **Prioridades:** Cada requisito tiene una prioridad asignada explícitamente, y los de nivel superior heredan la prioridad de los requisitos que dependen de ellos, a menos que se especifique lo contrario.
- **Entradas y salidas:** En las historias de usuario y casos de uso, las entradas y salidas están claramente identificadas, siguiendo un formato consistente.

## 1.3 Audiencia Destinada y Sugerencias de Lectura
Este Especificación de Requisitos de Software (ERS) está dirigida principalmente a la siguiente audiencia:

- **Miembros del equipo de proyecto:** Nuestro grupo, conformado por 4 compañeros responsables de este proyecto (Desarrollo de una plataforma para profesionales). Este documento muestra lo que hemos venido haciendo este semestre.
- **Profesor:** El profesor será el encargado de evaluar lo que hemos venido desarrollando durante el semestre, en los diferentes momentos de entrega.
- **Compañeros de clase:** Los estudiantes verán cómo hemos venido desarrollando nuestro proyecto. Ellos trabajan en el mismo proyecto para comparar los diferentes avances y desarrollos.

Este ERS contiene información esencial sobre la funcionalidad de la plataforma, los requisitos técnicos y el diseño. Se recomienda a los lectores comenzar revisando la Introducción para comprender el alcance del proyecto, seguida de los Requisitos Funcionales para obtener especificaciones detalladas. Los requisitos no funcionales y otras secciones de apoyo pueden revisarse en función de su relevancia para el rol del lector en el proyecto.

## 1.4 Requisitos del Sistema

### 1.4.1 Requisitos Funcionales

- **REQ001:** Agregar datos personales básicos
- **REQ002:** Registrarse con correo
- **REQ003:** Registrarse con redes sociales
- **REQ004:** Implementar autenticación segura
- **REQ005:** Recuperación de contraseña
- **REQ006:** Crear un perfil personal
- **REQ007:** Editar perfil profesional
- **REQ008:** Añadir experiencia laboral
- **REQ009:** Añadir tipo de educación
- **REQ010:** Añadir habilidades
- **REQ011:** Añadir certificados
- **REQ012:** Cargar foto de perfil y crear un banner personalizable
- **REQ013:** Gestionar conexiones
- **REQ014:** Recibir solicitudes de conexión
- **REQ015:** Rechazar solicitudes de conexión
- **REQ016:** Eliminar conexiones
- **REQ017:** Feed de noticias que se pueda actualizar
- **REQ018:** Crear publicaciones de texto (actualizaciones de estado)
- **REQ019:** Publicaciones de artículos
- **REQ020:** Compartir contenido multimedia
- **REQ021:** Implementar comentarios en las publicaciones
- **REQ022:** Motor de búsqueda
- **REQ023:** Búsqueda de perfiles de usuarios
- **REQ024:** Búsqueda de empresas
- **REQ025:** Búsqueda de ofertas de empleo
- **REQ026:** Filtrado de búsqueda por ubicación
- **REQ027:** Filtrado de resultado por industria
- **REQ028:** Filtrado de resultado por nivel de experiencia
- **REQ029:** Publicación de ofertas de empleo para empresas
- **REQ030:** Postulación a las ofertas de empleo
- **REQ031:** Ver estado de las postulaciones
- **REQ032:** Ver historial de postulaciones
- **REQ033:** Implementar mensajes entre conexiones
- **REQ034:** Obtener notificaciones en tiempo real para conexiones
- **REQ035:** Obtener notificaciones en tiempo real para mensajes
- **REQ036:** Obtener notificaciones en tiempo real para noticias
- **REQ037:** Configuración de la privacidad del perfil
- **REQ038:** Configuración de notificaciones
- **REQ039:** Configuración de ajuste generales de la cuenta
- **REQ040:** Cambio de privacidad dinámico
- **REQ041:** Control de actividad reciente
- **REQ042:** Importación de portafolios e importaciones
- **REQ043:** Compartir perfiles y publicaciones a otras redes sociales
- **REQ044:** Sincronización de información

### 1.4.2 Requisitos No Funcionales

- **REQNF001:** Escalabilidad del sistema (Flexibilidad)
- **REQNF002:** Mantenibilidad del software (Eficiencia de Desempeño)
- **REQNF003:** Documentación clara y accesible (Usabilidad)
- **REQNF004:** Soporte técnico eficiente (Usabilidad)
- **REQNF005:** Actualizaciones regulares del sistema (Eficiencia de Desempeño)
- **REQNF006:** Monitoreo del rendimiento del sistema (Eficiencia de Desempeño)
- **REQNF007:** Experiencia de usuario intuitiva (Usabilidad)
- **REQNF008:** Personalización de la experiencia del usuario (Flexibilidad)
- **REQNF009:** Resiliencia ante fallos (Seguridad)
- **REQNF010:** Consumo eficiente de recursos (Eficiencia de Desempeño)
- **REQNF011:** Actualización de contenido en tiempo real (Eficiencia de Desempeño)
- **REQNF012:** Seguridad en la transmisión de datos (Seguridad)
- **REQNF013:** Pruebas de usabilidad regulares (Usabilidad)
- **REQNF014:** Gestión de errores y excepciones (Eficiencia de Desempeño)
- **REQNF015:** Integración de feedback de usuarios (Usabilidad)
