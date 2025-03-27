![image](https://github.com/user-attachments/assets/506c3d9d-c8d5-4d7f-b9eb-558d9d6e9ec6)


# Proyecto App-UDP

Este proyecto es una aplicación de envío y recepción de archivos .mp3 mediante UDP multicast. Se implementa un mecanismo de fragmentación de archivos, así como un handshake para notificar a los clientes que el servidor está activo. El servidor reconstruye, guarda y reenvía los archivos al grupo multicast, mientras que los clientes pueden enviar archivos únicamente cuando detectan que el servidor está activo.

## Estructura del Proyecto

El proyecto se organiza en los siguientes paquetes:

- **org.AndrewP05.dto**  
  Contiene la clase `MiDatagrama`, que representa el objeto a enviar por UDP. Incluye información del emisor, un mensaje, identificador del archivo, número de fragmento actual, total de fragmentos y el contenido (en bytes) del fragmento.

- **org.AndrewP05.cliente.gui**  
  Contiene la clase `ClienteMulticastGUI`, que es la interfaz gráfica del cliente. Permite al usuario ingresar su nombre, mensaje, seleccionar un archivo .mp3 y enviarlo mediante UDP multicast. Además, los botones de envío permanecen deshabilitados hasta que se recibe el handshake del servidor.

- **org.AndrewP05.servidor.gui**  
  Contiene la clase `PrincipalSrv`, que implementa el servidor UDP multicast. Se une a un grupo multicast, envía un mensaje único de "SERVER_ACTIVE" como handshake, y luego recibe los fragmentos enviados por los clientes. Cuando se han recibido todos los fragmentos de un archivo, este se reconstruye, guarda en un directorio (con la extensión forzada .mp3) y se reenvía al grupo multicast. Además, la clase `PrincipalSrv` incluye una clase interna llamada `MiFragmento` para gestionar la recepción y reconstrucción de los archivos fragmentados.

## Diagrama de Clases

El siguiente diagrama de clases, generado con PlantUML, ilustra las principales clases y sus relaciones en el proyecto:

# Funcionamiento Detallado del Proyecto App-UDP

Este documento describe en detalle el funcionamiento de la aplicación para el envío y recepción de archivos `.mp3` utilizando UDP multicast, abarcando tanto la lógica del **servidor** como la del **cliente**.

---

## 1. Objeto de Comunicación: MiDatagrama

La clase `MiDatagrama` es la estructura fundamental para el intercambio de información entre el cliente y el servidor. Cada objeto `MiDatagrama` contiene:

- **emisor:**  
  Indica el origen del mensaje. Puede ser el nombre de un cliente o la cadena `"Servidor"` para mensajes generados por el servidor.

- **mensaje:**  
  Se utiliza para transmitir información textual. Por ejemplo, se usa para el *handshake* con el valor `"SERVER_ACTIVE"` o para mensajes regulares enviados por los clientes.

- **idArchivo:**  
  Un identificador único para el archivo. Este campo es esencial para agrupar los fragmentos que corresponden al mismo archivo cuando se envían en partes.

- **fragmentoActual:**  
  Indica el número del fragmento que se está enviando actualmente (empezando en 1).

- **totalFragmentos:**  
  Especifica el número total de fragmentos en los que se dividió el archivo.

- **archivoFragmento:**  
  Contiene el contenido en bytes del fragmento del archivo.  
  Con estos campos, tanto el cliente como el servidor pueden fragmentar y reconstruir archivos grandes, permitiendo que se transmitan a través de UDP.

---

## 2. Funcionamiento del Cliente (ClienteMulticastGUI)

### 2.1. Inicialización y Configuración

- **Interfaz Gráfica:**  
  La clase `ClienteMulticastGUI` implementa una GUI que permite:
  - Ingresar el nombre del usuario.
  - Ingresar un mensaje.
  - Seleccionar un archivo `.mp3` mediante un cuadro de diálogo.
  - Enviar el archivo fragmentado al grupo multicast.

- **Estado Inicial de los Botones:**  
  Los botones de **seleccionar archivo** y **enviar mensaje** se inician en estado *deshabilitado* para impedir que el usuario envíe mensajes si el servidor no está activo.

- **Unión al Grupo Multicast:**  
  Al iniciar, el cliente crea un `MulticastSocket` y se une al grupo multicast definido por la dirección `230.0.0.0` y el puerto `4446`.

### 2.2. Recepción del Handshake

- **Recepción del Mensaje de Handshake:**  
  Un hilo se encarga de escuchar mensajes en el grupo multicast. Cuando se recibe un objeto `MiDatagrama` cuyo `emisor` es `"Servidor"` y cuyo `mensaje` es `"SERVER_ACTIVE"`, se interpreta que el servidor está activo.

- **Habilitación de Botones:**  
  Al recibir este mensaje de handshake, la aplicación del cliente habilita los botones para seleccionar archivo y enviar mensaje, permitiendo que el usuario comience a interactuar.

### 2.3. Envío de Archivos

- **Selección del Archivo:**  
  El usuario selecciona un archivo `.mp3` a través del selector de archivos. Una vez seleccionado, se muestra la ruta en el área de mensajes.

- **Fragmentación del Archivo:**  
  El archivo se lee por completo y se divide en fragmentos de un tamaño predeterminado (por ejemplo, 1 KB).  
  Se calcula el número total de fragmentos a enviar.

- **Creación y Envío de MiDatagrama:**  
  Por cada fragmento:
  - Se crea un objeto `MiDatagrama` que contiene los datos del fragmento, junto con el identificador único del archivo (que combina el nombre del archivo y un timestamp), el número de fragmento actual y el total de fragmentos.
  - Este objeto se serializa y se envía como un `DatagramPacket` al grupo multicast.
  - Se notifica en la GUI la cantidad de fragmentos enviados.

---

## 3. Funcionamiento del Servidor (PrincipalSrv)

### 3.1. Inicialización y Configuración

- **Unión al Grupo Multicast:**  
  El servidor crea un `MulticastSocket` y se une al grupo multicast en el puerto `4446` utilizando la dirección `230.0.0.0`.

- **Envío del Handshake:**  
  Una vez unido al grupo, el servidor envía un único mensaje de *handshake* (`SERVER_ACTIVE`).  
  Este mensaje permite que los clientes habiliten sus botones y sepan que el servidor está activo.

- **Estado de la GUI del Servidor:**  
  La interfaz del servidor muestra mensajes de estado en un área de texto, indicando eventos como la unión al grupo, la recepción de fragmentos y la creación de directorios o archivos.

### 3.2. Recepción y Reconstrucción de Archivos

- **Recepción de Fragmentos:**  
  El servidor entra en un bucle infinito para recibir datagramas.  
  Cada datagrama es deserializado para obtener un objeto `MiDatagrama`.

- **Agrupación de Fragmentos:**  
  Los fragmentos se agrupan según el campo `idArchivo` en una estructura de tipo `Map<String, MiFragmento>`.  
  La clase interna `MiFragmento` almacena los fragmentos recibidos, el total esperado y controla si ya se han recibido todos los fragmentos.

- **Reconstrucción:**  
  Cuando se detecta que se han recibido todos los fragmentos de un archivo (es decir, cuando el método `completo()` devuelve `true`), el servidor reconstruye el archivo concatenando los fragmentos en el orden correcto.

### 3.3. Guardado del Archivo

- **Directorio de Guardado:**  
  El archivo reconstruido se guarda en un directorio relativo llamado `archivos_recibidos`.  
  Si el directorio no existe, el servidor lo crea.

- **Forzar la Extensión .mp3:**  
  Si el nombre del archivo (basado en el `idArchivo`) no termina en `.mp3`, se le añade esta extensión para asegurar la compatibilidad.

- **Confirmación en la GUI:**  
  La interfaz del servidor muestra un mensaje confirmando la ubicación y el nombre del archivo guardado.

### 3.4. Prevención de Ciclos

- **Filtrado de Mensajes Propios:**  
  El servidor filtra los mensajes cuyo `emisor` es `"Servidor"` y cuyo `mensaje` es `"SERVER_ACTIVE"` o `"REENVIO"`.  
  Esto evita que procese nuevamente los mensajes que él mismo envía, evitando ciclos de reenvío o procesamiento redundante.

---

## Resumen del Flujo de Comunicación

1. **Inicio del Servidor:**  
   - El servidor se une al grupo multicast y envía un mensaje de handshake (`SERVER_ACTIVE`).

2. **Inicio del Cliente:**  
   - El cliente se une al grupo multicast y, mientras no reciba el handshake, mantiene deshabilitados sus botones.
   - Al recibir el handshake, el cliente habilita sus botones para que el usuario pueda seleccionar un archivo y enviar mensajes.

3. **Envío del Archivo:**  
   - El cliente fragmenta el archivo `.mp3` y envía cada fragmento como un objeto `MiDatagrama`.
   - Cada fragmento contiene información que permite al servidor agruparlos y reconstruir el archivo.

4. **Recepción y Procesamiento en el Servidor:**  
   - El servidor recibe los fragmentos, los agrupa y, al completar la recepción, reconstruye el archivo.
   - El archivo se guarda en un directorio relativo, forzando la extensión `.mp3` si es necesario.
   - Se evita procesar nuevamente los mensajes enviados por el servidor para impedir ciclos.

Este flujo garantiza que los clientes solo puedan enviar archivos cuando el servidor está activo y que los archivos se reciban, reconstruyan y guarden correctamente en el servidor.
