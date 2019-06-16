## Creación de la aplicación en AAD

## Configuración de la aplicación en AAD



## Creación del almacén de claves
Desde el portal de azure en el servicio "Almacenes de claves" crearemos un nuevo almacén con las siguientes características:

- Nombre identificativo.
- Suscripción gratuita (en mi caso).
- El grupo de recursos será el creado anteriormente para la implementación de CLAPS.
- La ubicación será la misma que para los demás recursos.
- Las demás opciones podemos dejarlas por defecto.

## Creación del par de claves
Desde el almacén creado en la sección de "Claves", generaremos un nuevo par de claves con las siguientes características

- Opción: Generar.
- Nombre identificativo.
- Tipo de clave: RSA.
- Tamaño de la clave RSA: 2048.
- ¿Está habilitado?: Sí.

## Configuración del almacén de claves.


## Creación de la instancia de funciones
Desde el portal de azure en el recurso "Function App" podemos crear una nueva instancia de funciones con las siguientes características:

- Nombre identificativo.
- Suscripción gratuita (en mi caso).
- El grupo de recursos será el creado anteriormente para la implementación de CLAPS.
- El sistema operativo será Windows.
- El plan de hospedaje es irrelevante al estar en la prueba gratuita, podemos dejarlo por defecto en el plan de consumo.
- La ubicación será la misma que para los demás recursos.
- La pila en tiempo de ejecución será PowerShell a pesar de estar en versión preliminar.
- Para el almacenamiento podemos dejar que se cree como viene marcado por defecto.


## Creación de FunctionEncrypt.ps1
Desde la instancia de funciones creada, en el apartado "Funciones" crearemos una nueva función con las siguientes características:

- Entorno de desarrollo: En el portal.
- Plantilla o Tipo de función: Webhook y API o HTTP trigger.
- Nivel de autorización: Function.

Una vez creada sustituimos el código de ejemplo de la función por [este](https://raw.githubusercontent.com/Velaa98/CLAPS/master/Azure%20Functions/FunctionEncrypt.ps1).

## Configuración de FunctionEncrypt.ps1



## Creación de FunctionDecrypt.ps1
Desde la instancia de funciones creada, en el apartado "Funciones" crearemos una nueva función con las siguientes características:

- Entorno de desarrollo: En el portal.
- Plantilla o Tipo de función: Webhook y API o HTTP trigger.
- Nivel de autorización: Function.

Una vez creada sustituimos el código de ejemplo de la función por [este](https://raw.githubusercontent.com/Velaa98/CLAPS/master/Azure%20Functions/FunctionDecrypt.ps1).


## Configuración de FunctionDecrypt.ps1