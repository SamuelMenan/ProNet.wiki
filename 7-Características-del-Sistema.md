# Historias de Usuario - Proyecto ProNet

## HU-01 - Perfil Creado Automáticamente
- **Identificador**: HU-01
- **Como**: nuevo usuario registrado
- **Quiero**: que el sistema cree automáticamente un perfil con información mínima
- **Para**: poder comenzar a personalizarlo de inmediato
- **Criterios de Aceptación**:
  1. El sistema debe crear un perfil con la información mínima requerida automáticamente al completar el registro.
  2. El usuario puede ver su perfil inmediatamente después de registrarse.
- **Mockup**: 

![image](https://github.com/user-attachments/assets/30d33adb-bfe7-450d-963f-b10e8c30c78d)

- **Autor**: Samuel Mena Pupiales

---

## HU-02 - Agregar Datos Personales Básicos
- **Identificador**: HU-02
- **Como**: nuevo usuario
- **Quiero**: agregar mis datos personales básicos (nombre, apellidos, fecha de nacimiento)
- **Para**: completar mi perfil y asegurarme de que mi registro sea válido
- **Criterios de Aceptación**:
  1. El formulario de registro debe incluir campos para nombre, apellidos y fecha de nacimiento.
  2. Todos los campos deben ser obligatorios para completar el registro.
- **Mockup**:

![image](https://github.com/user-attachments/assets/5d4893a6-6e82-4ca2-88bb-3596587179e8)

- **Autor**: Samuel Mena Pupiales

---

## HU-03 - Registro con Correo Electrónico
- **Identificador**: HU-03
- **Como**: nuevo usuario
- **Quiero**: registrarme utilizando un correo electrónico válido
- **Para**: poder recibir una confirmación de registro y acceder a mi cuenta
- **Criterios de Aceptación**:
  1. El sistema debe permitir el registro con un correo electrónico válido.
  2. Se debe enviar un correo de confirmación al usuario después del registro.
- **Mockup**:

![image](https://github.com/user-attachments/assets/f3383c3d-9627-4c16-905d-64ad3b5979c6)

- **Autor**: Samuel Mena Pupiales

---

## HU-04 - Registro con Redes Sociales
- **Identificador**: HU-04
- **Como**: usuario
- **Quiero**: registrarme utilizando mis cuentas de redes sociales (Facebook, Google)
- **Para**: simplificar el proceso de registro y no tener que crear una nueva cuenta
- **Criterios de Aceptación**:
  1. El sistema debe ofrecer opciones de registro a través de plataformas de redes sociales como Facebook y Google.
  2. El usuario debe ser capaz de vincular su cuenta de red social al perfil creado.
- **Mockup**:

![image](https://github.com/user-attachments/assets/7bad2fc8-d08b-40ee-98c3-2c50b078de29)


- **Autor**: Samuel Esteban Mena

---

## HU-05 - Notificación de Registro Exitoso
- **Identificador**: HU-05
- **Como**: nuevo usuario
- **Quiero**: recibir una notificación de registro exitoso
- **Para**: saber que mi cuenta ha sido creada correctamente
- **Criterios de Aceptación**:
  1. Una notificación debe aparecer en la pantalla al completar el registro.
  2. El usuario debe recibir un correo electrónico confirmando el registro exitoso.
- **Mockup**:

![image](https://github.com/user-attachments/assets/f1a35b26-d832-4f23-9248-f6029ada9745)

- **Autor**: Samuel Mena Pupiales

---

## HU-06 - Iniciar sesión con correo y contraseña
- **Identificador**: HU-06
- **Como**: usuario registrado
- **Quiero**: iniciar sesión con mi correo y contraseña
- **Para**: acceder a mi perfil y gestionar mis configuraciones
- **Criterios de Aceptación**:
  1. El usuario debe poder ingresar sus credenciales (correo y contraseña) en un formulario.
  2. El sistema debe verificar que las credenciales sean correctas y dar acceso a la plataforma.
  3. Si las credenciales son incorrectas, debe mostrarse un mensaje de error.
- **Mockup**:

![image](https://github.com/user-attachments/assets/e6f9310f-4254-4ac1-aba8-0eb0e8310187)

- **Autor**: Daniel Felipe Guevara Rodríguez

---

## HU-07 - Iniciar sesión con redes sociales
- **Identificador**: HU-07
- **Como**: usuario registrado
- **Quiero**: iniciar sesión usando mis cuentas de redes sociales
- **Para**: evitar tener que recordar mis credenciales y acceder rápidamente
- **Criterios de Aceptación**:
  1. El usuario debe poder elegir una opción para iniciar sesión con redes sociales (Google, Facebook, etc.).
  2. Una vez autenticado, debe acceder directamente a la plataforma.
- **Mockup**:

![image](https://github.com/user-attachments/assets/1792afd2-c616-48ae-9eb4-3e72e0bbe751)

- **Autor**: Daniel Felipe Guevara Rodríguez

---

## HU-08 - Recuperar mi contraseña en caso de olvido
- **Identificador**: HU-08
- **Como**: usuario que ha olvidado su contraseña
- **Quiero**: poder recuperar mi contraseña desde la pantalla de inicio de sesión
- **Para**: poder acceder nuevamente a mi cuenta sin problemas
- **Criterios de Aceptación**:
  1. El usuario debe poder solicitar la recuperación de su contraseña desde la pantalla de inicio de sesión.
  2. El sistema debe enviar un enlace para restablecer la contraseña al correo registrado.
- **Mockup**:

![image](https://github.com/user-attachments/assets/a13ce6c5-232b-45a8-afea-3f2e83c33fb4)

- **Autor**: Daniel Felipe Guevara Rodríguez

---

## HU-09 - Recibir un correo de confirmación para restablecer contraseña
- **Identificador**: HU-09
- **Como**: usuario que ha solicitado recuperar su contraseña
- **Quiero**: recibir un correo con un enlace para restablecer mi contraseña
- **Para**: asegurarme de que solo yo pueda cambiar mi contraseña
- **Criterios de Aceptación**:
  1. El sistema debe enviar un correo con un enlace seguro para restablecer la contraseña.
  2. El enlace debe ser válido solo para el propietario de la cuenta.
- **Mockup**:

![image](https://github.com/user-attachments/assets/ea8e3dc9-c7d0-4929-8920-e111c5b33ae0)

- **Autor**: Daniel Felipe Guevara Rodríguez

---

## HU-10 - Ver un mensaje de error si los datos de inicio de sesión son incorrectos
- **Identificador**: HU-10
- **Como**: usuario
- **Quiero**: ver un mensaje de error si mis credenciales son incorrectas
- **Para**: entender que he cometido un error y poder corregirlo
- **Criterios de Aceptación**:
  1. El sistema debe mostrar un mensaje de error si el usuario ingresa un correo o contraseña incorrectos.
  2. El mensaje debe ser claro e indicar que las credenciales son incorrectas.
- **Mockup**:

![image](https://github.com/user-attachments/assets/cd0bb01d-17b1-4488-8b2f-5da97892f993)

- **Autor**: Daniel Felipe Guevara Rodríguez

---

## HU-11 - Compartir una actualización de estado en mi perfil
- **Identificador**: HU-11
- **Como**: usuario
- **Quiero**: compartir una actualización de estado en mi perfil
- **Para**: mantener a mis contactos al tanto de mis actividades o logros
- **Criterios de Aceptación**:
  1. El usuario debe poder publicar un estado en su perfil.
  2. El estado se puede compartir con contactos o el público, según la configuración de privacidad del usuario.
- **Mockup**:

![image](https://github.com/user-attachments/assets/afb54553-4cf9-459a-a9a3-5b59dc064fbe)

- **Autor**: Edison Andrés Chacua Quistial

---

## HU-12 - Publicar un artículo o texto
- **Identificador**: HU-12
- **Como**: usuario
- **Quiero**: publicar un artículo o texto en mi perfil
- **Para**: compartir conocimientos e ideas más detalladas con mis contactos
- **Criterios de Aceptación**:
  1. El usuario debe poder publicar un artículo o texto en su perfil.
  2. El contenido debe ser visible para sus contactos.
- **Mockup**:

![image](https://github.com/user-attachments/assets/bda1e3dc-473b-4988-8499-e9eee94f7e79)

- **Autor**: Edison Andrés Chacua Quistial

---

## HU-13 - Agregar contenido multimedia a mis publicaciones
- **Identificador**: HU-13
- **Como**: usuario
- **Quiero**: adjuntar imágenes o videos a mis publicaciones
- **Para**: hacer mis publicaciones más atractivas y dinámicas para mis contactos
- **Criterios de Aceptación**:
  1. El usuario debe poder adjuntar imágenes o videos a sus publicaciones.
  2. Las publicaciones con contenido multimedia deben ser más atractivas para los contactos.
- **Mockup**:

![image](https://github.com/user-attachments/assets/bccf33d0-5951-4a08-8300-99a3cc985191)

- **Autor**: Edison Andrés Chacua Quistial

---

## HU-14 - Comentar en publicaciones de otros usuarios
- **Identificador**: HU-14
- **Como**: usuario
- **Quiero**: poder comentar en las publicaciones de otros usuarios
- **Para**: interactuar y compartir opiniones en la plataforma
- **Criterios de Aceptación**:
  1. El usuario debe poder ver las publicaciones de otros usuarios.
  2. El usuario debe poder realizar comentarios en estas publicaciones.
- **Mockup**:

![image](https://github.com/user-attachments/assets/2a66d349-e63b-475c-829b-ffdf6a6aded0)

- **Autor**: Edison Andrés Chacua Quistial

---

## HU-15 - Recibir notificaciones sobre las interacciones con mis publicaciones
- **Identificador**: HU-15
- **Como**: usuario
- **Quiero**: recibir notificaciones cuando alguien interactúa con mis publicaciones
- **Para**: estar al tanto de las reacciones o comentarios de mis contactos
- **Criterios de Aceptación**:
  1. El usuario debe recibir notificaciones sobre interacciones en sus publicaciones.
  2. Las notificaciones deben incluir menciones de otros usuarios.
- **Mockup**:

![image](https://github.com/user-attachments/assets/1ad01442-a28a-4832-a15c-7324fdde8d14)

- **Autor**: Edison Andrés Chacua Quistial

---

## HU-16 - Eliminar Conexiones
- **Identificador**: HU-16
- **Como**: usuario
- **Quiero**: eliminar conexiones no deseadas de mi red
- **Para**: mantener una red profesional actualizada y relevante
- **Criterios de Aceptación**:
  1. Eliminar conexiones no deseadas.
  2. Mantener mi red profesional actualizada y relevante.
- **Mockup**:

![image](https://github.com/user-attachments/assets/1caf4a22-e361-47d3-a40c-eb89b26e2679)

- **Autor**: Oskar Julian Ortiz Ortiz

---

## HU-17 - Feed de Noticias Actualizable
- **Identificador**: HU-17
- **Como**: usuario
- **Quiero**: ver un feed de noticias actualizable
- **Para**: mantenerme al tanto de las últimas actualizaciones de mi red
- **Criterios de Aceptación**:
  1. El feed de noticias debe actualizarse con las publicaciones recientes de los contactos.
  2. El usuario debe poder actualizar el feed para ver nuevos contenidos.
- **Mockup**:

![image](https://github.com/user-attachments/assets/ae779757-7d6b-4c5f-a8ef-2b259d505685)

- **Autor**: Oskar Julián Ortiz Ortiz

---

## HU-18 - Crear Publicaciones de Texto
- **Identificador**: HU-18
- **Como**: usuario
- **Quiero**: crear publicaciones de texto (actualizaciones de estado)
- **Para**: compartir mis pensamientos y actividades con mi red profesional
- **Criterios de Aceptación**:
  1. El usuario debe poder crear publicaciones de texto.
  2. Las publicaciones deben poder compartirse con su red de contactos.
- **Mockup**:

![image](https://github.com/user-attachments/assets/02f1e63c-b5f4-45ef-bac0-80b45714eb4a)

- **Autor**: Oskar Julián Ortiz Ortiz

---

## HU-19 - Publicaciones de Artículos
- **Identificador**: HU-19
- **Como**: usuario
- **Quiero**: publicar artículos en mi perfil
- **Para**: compartir conocimientos y experiencias profesionales detalladas con mis contactos
- **Criterios de Aceptación**:
  1. El usuario debe poder publicar artículos en su perfil.
  2. El contenido debe ser visible para sus contactos.
- **Mockup**:

![image](https://github.com/user-attachments/assets/8560c5aa-b91d-4e06-9986-95d0bfcd9ce9)

- **Autor**: Oskar Julián Ortiz Ortiz

---

## HU-20 - Compartir Contenido Multimedia
- **Identificador**: HU-20
- **Como**: usuario
- **Quiero**: compartir contenido multimedia (imágenes, videos, documentos)
- **Para**: enriquecer mis publicaciones y hacerlas más atractivas para mi red
- **Criterios de Aceptación**:
  1. El usuario debe poder adjuntar contenido multimedia en sus publicaciones.
  2. Las publicaciones deben mostrar correctamente el contenido adjunto para la red de contactos.
- **Mockup**:

![image](https://github.com/user-attachments/assets/f72eaf44-0eb3-4f32-a93d-1069c1072a89)

- **Autor**: Oskar Julián Ortiz Ortiz



