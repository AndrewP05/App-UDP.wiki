# Aplicativos Para enviar mensajes con conexiones UDP-Multicast
Aplicativo que permite enviar mensajes en un grupo multicast con conexiones UDP, envía un nombre, un mensaje y un archivo .mp3 adjunto.
## Herramientas 
| Requerimientos | Versión |
| ------------- | ------------- |
| JDK | 17 o superior |

# **Sistemas Distribuidos**  

## **Integrantes**   
- **Andres Santiago Puentes Munevar**  

### **Profesor:**  
**Giovanny Alexander Briceño Riveros**  

📍 **Bogotá, 2025**  

---  

## **Instrucciones para Descargar y Ejecutar el Programa en Visual Studio Code IDE 1.97.2**  

### **1️⃣ Descargar Visual Studio Code IDE 1.97.2**  
Si aún no tienes Visual Studio Code instalado, sigue estos pasos:  
1. Descarga  Visual Studio Code 1.97.2 desde la página oficial:  
   - [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download)  
2. Instala Visual Studio Code siguiendo las instrucciones según tu sistema operativo.  
3. Asegúrate de tener configurado **Python 3.x o superior**.  

### **2️⃣ Clonar el Repositorio**  
1. Abre la terminal o Git Bash y ejecuta:  
   ```bash
   git clone [URL_DEL_REPOSITORIO]
   ```
2. Abre Visual Studio Code y selecciona **"Abrir Archivo"**.  
3. Navega hasta la carpeta donde clonaste el repositorio y ábrelo.  

### **3️⃣ Ejecutar la Aplicación**  
1. Al abrir la carpeta del aplicativo, buscamos en la carpeta **src** y vamos a **servidor**
2. En **servidor** ejecutamos `PrincipalSrv.java`.
3. Al ejecutar `PrincipalSrv.java` iniciamos el servidor.
4. Vamos a la carpeta **cliente** y ejecutamos `ClienteMulticastGUI.java`
5. Podemos ejecutar cuantos clientes queramos, donde podemos completar los campos: (Nombre, Mensaje, Archivo .mp3) y en los demás se vera la información enviada.

