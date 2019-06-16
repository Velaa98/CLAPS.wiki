El funcionamiento de CLAPS se basa casi en su totalidad en el uso de los servicios de Azure con el fin de que sea lo más transparente posible para los usuarios que hagan uso de CLAPS en sus equipos.


## Componentes
CLAPS internamente hace uso de varios recursos, pero principalmente todo el funcionamiento se basa en los siguientes componentes:

### Agente
Actualmente un script de PowerShell instalado y configurado como tarea programada en el lado del cliente, se encarga de generar unas credenciales aleatoreas gracias al métedo GeneratePassword del framework .NET que cumplan con ciertos requisitos en cuanto a longitud y complejidad de carácteres especiales.

Una vez se han generado las credenciales obtiene del equipo el DeviceID gracias al ejecutable "dsregcmd.exe /status" que permite ver datos acerca de la unión del equipo con AAD, entre ellos, el ID de dispositivo.

Envía a la función de azure el DeviceID y las credenciales bajo HTTPS y se queda esperando la respuesta de esta, dependiendo de la respuesta de la misma se hace el cambio de las credenciales para el sid500 o no.

### Función para cifrar y almacenar las credenciales


### Aplicación del administrador


### Función para descifrar y obtener las credenciales
