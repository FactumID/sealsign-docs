# Changelog
# SealSign Engine

### 4.15.2
Correcciones

* Se mantiene el código de error del motor en los errores de firma devueltos por los proveedores, en lugar de sustituirlo por uno genérico.


---

### 4.15.1


---

### 4.15.0


---

### 4.13.1
### Funcionalidades
- Trazas configurables para el servicio de Revoke
- Mostrar el nombre completo junto al login, Nombre Apellido (dominiousuario), en el buscador de usuarios de las reglas de uso, para poder identificar cuentas con login opaco tipo A30234.
- Buscar usuarios locales y del dominio en las reglas de uso cuando la máquina está en dominio.
- Añadir caché de 24 horas a la resolución de nombres contra el Active Directory, para que el buscador de usuarios responda de inmediato.
- Permitir subir el mismo certificado varias veces desde /users (requiere desplegar también SealSignDSSService).
- Unificar la tabla de usuarios autorizados de /users con la de administración: una sola columna «Cuenta de Usuario» con el nombre completo, eliminando la columna «Nombre».
- Ampliar el desplegable del buscador de usuarios para poder distinguir cuentas con nombres parecidos.

### Mejoras
- Soporte para STARTTLS en la conexión a servidores SMTP

### Correcciones
- Se corrige el nombre duplicado al añadir usuarios a una regla de uso (DOMINIOusuarioDOMINIOusuario), que impedía a esos usuarios usar el certificado desde el cliente.
- Se normaliza la cuenta de usuario a su forma canónica DOMINIOusuario al guardarla en la regla de uso, para que coincida con la identidad que compara la autorización al firmar.
- Se corrige el guardado de las fechas de validez de las reglas de uso, que se enviaban sin convertir a UTC y hacían que una regla creada «desde ahora» naciera inactiva durante el desfase de la zona horaria.
- Se corrige la visualización de las fechas de validez de los usuarios de las reglas de uso, que se mostraban en UTC en lugar de en la hora del usuario.
- Se corrige el buscador de las secciones de las reglas de uso —usuarios, certificados, procesos, equipos y URL—, que no filtraba correctamente porque incluía el texto de los botones de acción en la búsqueda.
- Se corrige el buscador de las secciones de las reglas de uso para que no duplique los manejadores de evento ni oculte la cabecera de la tabla al filtrar.
- Se corrige el error «Value cannot be null. Parameter name: password» al importar un certificado desde /users.
- Se corrige la validación de contraseña obligatoria al importar un certificado, que se mostraba aunque la contraseña estuviera introducida.
- Se corrige el recorte de los botones de aceptar y cancelar aos, procesos, equipos y URL en el modal de reglas de uso.
- Se corrige la lentitud del buscador de usuarios de las reglas de uso, que tardaba hasta 32 segundos por esperas de red al consultar el directorio.


---

### 4.13.0
#### Nuevas funcionalidades
- Meter las URL, procesos, equipos en los informes diarios.
- Recuperar el nombre y apellido desde el AD y mostrarlo en los procesos.
- Manejo firma PSS para autenticaciones TLS1.3.

#### Correcciones
- Se cambia la instalación de la carpeta del fichero TSL del DSR al DSS, para solucionar un error al verificar una firma cuando el DSR no esta instalado.
- Se corrigen error en los scripts de migración de la versión 4.12 en Oracle.
- Se corrige referencia del instalador de OTP para que instale la plantilla por defecto del código OTP.

---

### 4.12.0
#### Funcionalidades

- Conformidad mejorada con la regulación eIDAS2
- Seguridad reforzada en la validación de certificados
- Funcionalidad avanzada de re-sellado y preservación
- Búsqueda y gestión de usuarios optimizada

#### Cambios técnicos

- Soporte para firmas CAdES-LTA ENVELOPING
- Nuevo sistema de metadatos
- Mejor manejo de errores y trazabilidad

---

### 4.11.0
#### Funcionalidades

- Recuperar reglas de uso por múltiples id de certificado desde el servicio
- Recuperar los certificados filtrados desde el servicio de KeyControl
- Recuperar con filtros todos los certificados o los de un usuario para el servicio de Admin

---

### 4.10.4
#### Bugs

- Se arregla problema con propiedades que no existen dentro del subject de un certificado cuando se activa la ofuscación del DNI en el widget .

---

### 4.10.3
#### Funcionalidades
- Se Mejora el algoritmo de búsqueda de usuarios del active directoy en el panel de administración de SealSign para que filtre los usuarios por empresa en caso de la tengan asignada.
- Se añade funcionalidad para ofuscar la información del DNI, NIE y NIF que aparece en el widget de la firma con certificado.

#### Bugs
- Se arregla problema al eliminar certificados desde el panel de usuarios (power user).

---

### 4.10.2
#### Funcionalidades
- Se mejoran las trazas del remote document provider en el BSS y DSS para que cuando se produzca un error muestre el contenido del body del mensaje.

#### Bugs
- Se arregla problema en el resposive de algunas páginas.
- Se corrige error en los desplegables de busqueda de usuarios en el active directory, que mostraba los nombres de usuarios con el carácter %

---

### 4.10.1
#### Bugs

- Se arregla problema en el responsive de los modales de las reglas de uso 
- Se arregla problema al eliminar usuarios de las reglas de uso 
- Se arregla problema de refrescamiento de la hora de creación de la regla de uso
- Se arregla problema en el servicio de notificaciones que no permitía que arrancara
- Se arregla problema que no permitía ver el detalle de un certificado 
- Se añade mensaje de error al visor de eventos al importar un certificado que ya existe en la DB
- Se arregla problema "Thread Abort" que se presentaba al subir un certificado
- Se arregla error que se producía al ejecutar los comandos de monitorización de licencias

---

### 4.10.0
#### Mayor visibilidad y control de los certificados

- Auditoría detallada: Consulta de forma sencilla y rápida el historial de uso de cada certificado directamente desde el listado de Certificados de Servidor.
- Filtro avanzado: Filtra los registros de auditoría por certificado específico para un análisis más preciso.
- Identificación clara: Los certificados utilizados se indican claramente en los registros de auditoría, con un enlace directo al certificado en cuestión.
- Información detallada: En el listado de Certificados de Servidor se muestra información adicional como el nombre descriptivo, el correo electrónico del propietario y se resaltan visualmente los certificados expirados.
- Búsqueda flexible: Filtra los certificados por nombre descriptivo y/o correo electrónico para localizarlos rápidamente.

#### Gestión simplificada de reglas de uso

- Interfaz renovada: La sección de Reglas de Uso presenta un diseño más intuitivo y fácil de usar.
- Búsqueda potente: Localiza rápidamente las reglas de uso gracias al buscador avanzado, que considera múltiples criterios como nombres de usuarios, máquinas, URLs, procesos y certificados.
- Navegación intuitiva: Accede fácilmente a las reglas de uso asociadas a un certificado específico desde el listado de certificados.
- Exportación flexible: Genera informes en formato .csv para un análisis detallado de las reglas de uso.

#### Notificaciones y automatización

- Informes personalizados: Configura el envío automático de informes por correo electrónico sobre el uso de certificados y el número de firmas por usuario, seleccionando la frecuencia que más te convenga (diaria, semanal o mensual).
- Notificaciones de expiración: El servicio de notificación de certificados expirados incluye ahora información adicional como el nombre descriptivo y el correo electrónico del propietario, así como el equipo desde el que se envía la alerta.
- Configuración simplificada: Ahora es posible configurar el servicio SMTP sin necesidad de introducir el correo electrónico y la contraseña de la cuenta.

#### Otras mejoras

- Calendario integrado: Utiliza el calendario para seleccionar fácilmente los rangos de fechas en los filtros.
- Registro de auditoría: Se ha añadido un registro de auditoría para rastrear los cambios en la configuración SMTP.

---

### 4.9.4
#### Bugs

- Se arregla error que se producía al ejecutar los comandos de monitorización de licencias

---


# Clickonce

### 4.11.1
#### Funcionalidades

- Firma con certificados de curva elíptica (ECDSA).
- Mensajes mejorados para los fallos del SDK de Wacom al ejecutar con privilegios elevados (componente COM no registrado) y cuando falta el entorno de ejecución de Java.

#### Bugs

- Se corrige el error al pulsar los botones de la pantalla de firma en la firma biométrica externa y se controla una respuesta nula de BeginSignatureProvider.
- Se muestra un mensaje claro al intentar una firma biométrica interna en un tenant SaaS, en lugar de un error de referencia nula.
- Se restaura la versión del servidor al restablecer la configuración de la tableta.

---

### 4.11.0
#### Funcionalidades

- Nuevo instalador MSI: instalación silenciosa, parámetros UPDATEURL, AUTOMATICUPDATES, SIGNALR_HTTP_PORT y SIGNALR_HTTPS_PORT, y despliegue masivo por GPO, Intune o SCCM.
- Puertos locales configurables desde la ventana de la bandeja, los parámetros del instalador o la directiva de grupo.
- Orígenes de sitio web permitidos (AllowedOrigins).
- Actualizaciones automáticas con control del administrador.
- Configuración de HTTPS local integrada (sin scripts).
- Migración automática desde la instalación ClickOnce anterior.

---

### 4.10.6
#### Bugs

- Mejoras de seguridad en la comunicación entre SaaS y ClickOnce.
- Se mantiene la retrocompatibilidad con versiones anteriores.

---

### 4.10.5
#### Funcionalidades

- Se añade funcionalidad que permite organizar eliminar automáticamente los logs que tenga mas de 14 días de antigüedad.
- Se añade funcionalidad para permitir iniciar una nueva firma mientras la ventana de firma con certificado aún está esperando a que el usuario la cierre.

#### Bugs

- Se corrige ruta del fichero de arranque, que se usa al marcar el check de inicio automático al arrancar Windows.
- Se arregla problema con las rutas manejadas por el fichero Run-JavaProxyBss.bat
- Se corrige problema en la actualización automática de las librerías de java y el .bat de lanzamiento.

---

### 4.10.4
#### Funcionalidades

- Cancelar el proceso de firma actual desde SignalR.

#### Bugs

- Se arregla problema con el posicionamiento de los botones de firma en modelos de tabletas Wacom STU-500.
- Se corrige problema, no llegaba la respuesta al OperationComplete al presionar el botón X de la ventana de firma de las Wacom STU-540.

---

### 4.10
#### Funcionalidades 

- Se añade función para lanzar aplicaciones externas mediante comandos de Windows a través de Clickonce.

---

### 4.9.0
#### Bugs

- Se arregla cierre inesperado en el aplicativo.
- Se arregla problema al cerrar los modales de la firma externa.
- Se arregla problema de rendimiento.

---

### 4.8.1
#### Bugs:
- El error no se muestra cuando el tiempo de firma excede el límite entre la generación del intento y la firma en la tableta.
- El error no se muestra si la solicitud ya ha sido firmada.
- Si la sesión expira tras el inicio de sesión (401), no redirecciona a la página configurada.
- Modificar los textos en la pantalla del botón de firma:
 En el cuerpo de la página, reemplazar "ClickOnce" por “Cliente de firma SealSign”.
 En el botón, cambiar los textos a “Descargar cliente de firma”.
- Asegurar la visualización de los botones en el modelo ePad.

---

### 4.8.0
#### Funcionalidades:
- Se añade la funcionalidad de firma externa desde SaaS.

---

### 4.7.0
#### Funcionalidades:
- Se agregan botones a la ventana que se muestra en el PC de firma biométrica con modelos de tabletas STU.

---

### 4.6.5
#### Funcionalidades:
- Se agregan nueva funcionalidad para verificar si un certificado es valido para firmar.

#### Bugs:
- Se aumenta el timeout de desconexión para que la conexión de SignalR no se cierre inesperadamente.


