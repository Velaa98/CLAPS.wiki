CLAPS es un proyecto muy extenso para el cual quedan muchas cosas por hacer. Si bien se ha llegado a una versión "funcional", quedan muchos aspectos que pulir en cuanto a seguridad, integridad de datos para que sea totalmente fiable y no sea posible perder el acceso al sid500 del equipo, y muchas funcionalidades.


## Integridad de los datos
- No hay comprobaciones para asegurar la integridad de los datos, si se actualizan las credenciales almacenadas en la extensión de dispositivo y el cliente no cambia las credenciales, se pierde el acceso.
- No se controlan los timeout dentro de la función, si por algún motivo la función se queda esperando el timeout por defecto, aumenta el costo innecesariamente.

## Seguridad
- Autenticación con el usuario para usar decrypt.ps1.
- Las referencias de la clave de cifrado(nombre del almacén de claves, nombre de clave y versión) están configuradas en la función en claro.
- Siempre se usa la misma clave para cifrar, podrían hacerse grupos de usuarios y para cada uno de ellos usar una clave diferente.
- Asignar solo los permisos necesarios a la instancia de funciones en el almacén de claves.
- La aplicación de AAD es la misma para cifrar que para descifrar, habría que ver si es posible y conviene separlo en dos aplicaciones.

## Funcionalidades
- Establecer y gestionar la periodicidad del cambio de credenciales.
- Definir el método de distribución e instalación del agente.
- Logs en local y en la nube.
- Auditoria para ver quien ha usado Decrypt.ps1 y para que equipo.