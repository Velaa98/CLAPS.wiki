El funcionamiento de CLAPS se basa casi en su totalidad en el uso de los servicios de Azure con el fin de que sea lo más transparente y liviano posible para los equipos.


## Componentes
CLAPS internamente hace uso de varios recursos, pero principalmente todo el funcionamiento se basa en los siguientes componentes:

### Agente en el equipo de los clientes
Un script de PowerShell instalado y configurado como tarea programada en el lado del cliente, se encarga de generar unas credenciales aleatoreas gracias al métedo GeneratePassword del framework .NET que cumplan con ciertos requisitos en cuanto a longitud y complejidad de carácteres especiales.

Una vez se han generado las credenciales obtiene del equipo el DeviceID gracias al ejecutable "dsregcmd.exe /status" que permite ver datos acerca de la unión del equipo con AAD, entre ellos, el ID de dispositivo.

Envía a la función de azure el DeviceID y las credenciales bajo HTTPS y se queda esperando la respuesta de esta, dependiendo de la respuesta de la misma se hace el cambio de las credenciales para el sid500 o no.


### Función para cifrar y almacenar las credenciales
Recibe la información del agente y obtiene el token de acceso para trabajar con la API de Microsoft Graph, consulta todos los dispositivos y busca el ObjectID que corresponde al DeviceID recibido, a su vez comprueba que la unión del equipo con AAD es la correcta para poder continuar, ya que si el tipo de unión no permite iniciar sesión en el dispositivo (dispositivos móviles por ejemplo) no nos interesa continuar con el proceso.

Una vez se obtiene el ObjectID se solicita el token de acceso para trabajar con la API de Key Vault, codifica las credenciales en claro a Base64 y las envía a Key Vault para que sean cifradas con el par de claves configurado en la función.

En la respuesta de la API de Key Vault vienen las credenciales cifradas y una URL que hace referencia a la clave pública y su versión con la que se ha cifrado. Estos datos son almacenados en una extensión abierta del dispositivo mediante la API de Microsoft Graph.

Si todo el proceso se ha realizado con éxito se devuelve una confirmación al agente para que cambie las credenciales en local.


### Aplicación del administrador
Es el único método para recuperar las credenciales en claro. Se autentica de forma transparente para el usuario contra la API de Microsoft Graph y obtiene el token de acceso para trabajar con esta, consulta la lista completa de los DeviceID y el nombre del equipo para que el administrador elija el DeviceID del equipo que quiere recuperar las credenciales y se lo manda a la función para descifrar las credenciales. En cuestión de segundos se devuelve las credenciales en claro para el equipo en cuestión.


### Función para descifrar y obtener las credenciales
Recibe el DeviceID que corresponde al equipo cuyas credenciales se desean recuparar. Obtiene el token de acceso para trabajar con la API de Microsoft Graph y consulta a esta el ObjectID correspondiente al DeviceID y recupera las credenciales cifradas y la url anteriormente mencionada.

Obtiene el token de acceso para trabajar con la API de Key Vault y solicita el descifrado de las credenciales. En la respuesta de la API tenemos las credenciales en Base64, se decodifican a unicode y son devueltas en claro a la aplicación del administrador.