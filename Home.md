# Aplicativos Para Monitorear servidores
Aplicativo que permite monitorear el estado de uno o mas servidores, permitiendo el reinicio automático de los mismos.
## Herramientas 
| Requerimientos | Versión |
| ------------- | ------------- |
| Python | 3.x o superior |

# Aplicativos Para Balancear carga de servidores
Aplicativo que permite balancear la carga de clientes entre servidores, recibiendo las conexiones de los clientes en un puerto especifico y redireccionando las peticiones al servidor indicado 
## Herramientas 
| Requerimientos | Versión |
| ------------- | ------------- |
| Python | 3.x o superior |

# **Sistemas Distribuidos**  

## **Integrantes**  
- **Brian Alexander Amezquita Parada**  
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
1. Entramos al **cmd** y escribimos el comando: `cd ruta del la carpeta Monitor-Balanceador`
2. Luego escribimos `cd env/scripts`
3. Escribimos `.\activate`
4. Volvemos a la ruta de la carpeta Monitor-Balanceador con el comando `cd ..` el cual pondremos dos veces
5. Ya en la ruta de la carpeta Monitor-Balanceador escribiremos el siguiente comando: `Python monitor.py`
6. Con esto nos mostrara la consola del monitor y nos mostrara el estado de los servidores
7. Iniciamos otro **cmd** y escribimos el comando: `cd ruta del la carpeta Monitor-Balanceador`
8. Ya en la ruta de la carpeta Monitor-Balanceador escribiremos el siguiente comando: `Python balanceador.py`
9. Nos mostrara la consola del balanceador, el puerto donde escucha el balanceador las peticiones del cliente y la redirección a los distintos servidores

