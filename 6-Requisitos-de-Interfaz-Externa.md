## 3. External Interface Requirements

### 3.1 Interfaces de Usuario
La interfaz de usuario de Pronet está diseñada para ser intuitiva y fácil de usar, siguiendo las pautas de **Material Design**. Esta elección garantiza una experiencia de usuario consistente y accesible en todas las plataformas. 

- **Pantallas Principales**: Cada pantalla incluirá botones estándar como "Ayuda", "Guardar" y "Cancelar", que estarán presentes en todas las secciones para proporcionar una navegación fluida.
- **Diseño de Pantallas**: Se establecerán restricciones en el diseño de las pantallas para asegurar la uniformidad y la legibilidad. Las fuentes, colores y tamaños de botones serán coherentes.
- **Atajos de Teclado**: Se implementarán atajos de teclado para facilitar la navegación rápida y mejorar la accesibilidad para usuarios avanzados.
- **Mensajes de Error**: Los mensajes de error se mostrarán en formato emergente, asegurando que los usuarios puedan entender y resolver rápidamente cualquier problema. Se definirá un estándar para la redacción de estos mensajes, priorizando la claridad y la acción recomendada.

![image](https://github.com/user-attachments/assets/cf1d4a5b-7831-4f0f-9e4b-eccdaa94c37c)

### 3.2 Interfaces de Hardware
Pronet es compatible con una variedad de dispositivos que permiten a los usuarios acceder a la plataforma desde cualquier lugar.

- **Dispositivos Soportados**: La plataforma es accesible desde dispositivos móviles (iOS y Android) y computadoras de escritorio (Windows y macOS), lo que garantiza una amplia disponibilidad.
- **Interacción con Hardware**: La comunicación entre el software y el hardware se realizará a través de conexiones **Wi-Fi** y **Bluetooth**, permitiendo interacciones fluidas y en tiempo real. Por ejemplo, se facilitará el uso de dispositivos de entrada como teclados y ratones para una mejor experiencia de usuario.
- **Protocolos de Comunicación**: Se definirán protocolos de comunicación claros que aseguren una integración eficaz con los diferentes tipos de hardware, minimizando la latencia y optimizando el rendimiento del sistema.

### 3.3 Interfaces de Software
El sistema se integrará con varios componentes de software para ofrecer una funcionalidad robusta.

- **Base de Datos**: Pronet utilizará una base de datos **MySQL** para el almacenamiento de datos de usuarios. La estructura de la base de datos se diseñará para ser escalable y eficiente, asegurando tiempos de respuesta rápidos.
- **Tecnologías Usadas**: Utilizaremos **Node.js** como entorno de ejecución para el backend y **React** para el desarrollo de la interfaz de usuario. Esta combinación nos permitirá crear una aplicación altamente responsiva y eficiente.
- **Integraciones Externas**: Se conectará a **API** de terceros para servicios de autenticación (como OAuth) y procesamiento de pagos (como Stripe), facilitando una experiencia de usuario fluida y segura.
- **Intercambio de Datos**: Se identificarán los datos que se intercambiarán entre componentes de software, incluyendo usuarios y transacciones, y se describirá la naturaleza de estas comunicaciones.

### 3.4 Interfaces de Comunicaciones
Las comunicaciones dentro de Pronet se diseñarán para ser seguras y eficientes.

- **Protocolos de Comunicación**: Las comunicaciones en Pronet se llevarán a cabo utilizando el protocolo **HTTPS** para garantizar la seguridad de los datos en tránsito. Esto protegerá la información sensible de los usuarios, como credenciales y datos financieros.
- **Formato de Mensajes**: Todos los mensajes entre el cliente y el servidor se formatearán en **JSON**, lo que facilitará la interoperabilidad y la comprensión de los datos intercambiados.
- **Seguridad de la Comunicación**: Se implementarán mecanismos de encriptación adicionales para proteger datos sensibles durante la transferencia. También se establecerán estándares de seguridad, como autenticación de dos factores, para los accesos críticos.
- **Transferencia de Datos**: Se especificarán tasas de transferencia de datos y mecanismos de sincronización para asegurar que la comunicación entre el cliente y el servidor se realice de manera eficiente, minimizando los retrasos y asegurando la disponibilidad del servicio.

