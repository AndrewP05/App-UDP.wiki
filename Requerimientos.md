## **Funcionalidades Balanceador**  
| Código | Descripción | Usuario | Desarrollador |
| ------------- | ------------- | ------------- | ------------- | 
| Rq01 | El sistema debe seleccionar dinámicamente el servidor backend con el menor número de conexiones activas, leyendo y actualizando de forma segura el archivo JSON (active_servers.json) que contiene la configuración (host, port y opcionalmente 'activos') de cada servidor, incrementando el contador al asignar una nueva conexión y decrementándolo al finalizarla, validando la existencia y formato correcto del archivo, la disponibilidad de servidores y manejando adecuadamente errores en lectura/escritura, para así establecer una conexión proxy bidireccional (mediante hilos que reenvían datos entre el cliente y el servidor) garantizando la integridad y consistencia de la información. | N/A | Andres Puentes - Brian Amezquita |







 | N/A | Andres Puentes |
