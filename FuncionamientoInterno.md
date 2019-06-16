## Componentes

Como ya se ha comentado, la versión actual de CLAPS funciona y es posible gracias a algunos servicios de Azure y sus funcionalidades.

Consta de 4 componentes:

- Agente: Instalado y configurado en el lado del cliente, se encarga de generar unas credenciales aleatoreas gracias al "módulo XXXX" de .NET que cumplan con ciertos requisitos.
Una vez se han generado las credenciales obtiene del equipo el DeviceID gracias a "XXX.exe /status" que permite ver datos acerca de la unión del equipo, entre ellos, el ID de dispositivo.
Envía a la función de azure el DeviceID y las credenciales bajo HTTPS y se queda esperando la respuesta de esta, dependiendo de la respuesta de la misma se hace el cambio de las credenciales para el sid500 o no.

- Función para cifrar: Recibe las credenciales del equipo y su DeviceID
- Aplicación del administrador:
- Función para descifrar: