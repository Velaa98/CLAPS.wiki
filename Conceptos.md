## LAPS
LAPS (Local Administrator Password Solution) es una solución oficial de Microsoft para solventar el problema expuesto. Trabaja única y exclusivamente con Active Directory, por ende no es compatible con los nuevos entornos empresariales que hacen uso de [AAD](#azure-active-directory), además hay que recalcar la necesidad de infraestructura, ya que su funcionamiento se basa en la presencia de un controlador de dominio.
El funcionamiento es simple, gracias a un agente instalado en cada uno de los equipos, se generan credenciales aleatoreas y estas son almacenadas en una propiedad oculta del equipo en el controlador de dominio. De modo que solo usuarios autorizados tienen acceso a las credenciales.


## SLAPS
SLAPS (Serverless Administrator Password Solution) es una solución creada por [John Seerden](https://www.srdn.io/about/) como alternativa a LAPS si nos encontramos en un entorno en la nube. Es una muy buena iniciatiba pero que a día de hoy su desarrollo no continua, a pesar de ello ha servido para realizar pruebas en las primeras versiones de CLAPS. 

## LAPS vs SLAPS/CLAPS
LAPS está pensado para trabajar en local con Active Directory a diferencia de SLAPS o CLAPS, que están pensados para trabajar en la nube con Azure Active Directory. Debido al funcionamiento de [AD](#active-directory) y [ADD](#azure-active-directory), no es posible implementar LAPS en la nube sin hacer modificaciones en su funcionamiento. Por ende a pesar de tener los mismos objetivos y querer solucionar el mismo problema, las diferencias radican en el entorno empresarial para el cual están desarrolladas y su funcionamiento interno.


## SLAPS vs CLAPS
Ambas soluciones tienen el mismo objetivo y hacen uso de los mismos servicios de Azure, sin embargo el funcionamiento interno de cada una de ellas es diferente. Una gran diferencia a tener en cuenta es el lugar donde se almacenan las claves y como, ya que si un atacante consigue acceso a dicho almacén tendría a su disposición todas las credenciales, si estás están cifradas le quedaría una capa de seguridad que superar.

En el caso de SLAPS usa como almacén de claves los secretos de [Azure Key Vault](#azure-key-vault), esto aumenta el coste final si implementamos SLAPS ya que cuando hacemos uso de Key Vault pagamos por cada recurso que almacemos, en esta ocasión deberíamos pagar por cada una de las credenciales almacenadas además de las operaciones que se hagan con estas como son las actualizaciones o las consultas cuando se quiera hacer uso de las credenciales.

En CLAPS esto se ha solucionado usando como almacén de claves el propio [ADD](#azure-active-directory), el cual en un entorno empresarial ya está pagado y por ende aprovecha mejor el recurso contratado. Key Vault queda exclusivamente reservado para almacenar pares de claves con las cuales se cifraran cada una de las credenciales, aportando un nivel extra de seguridad.


## Active Directory
Es el servicio que aporta Microsoft para gestionar sus entornos empresariales. Depende de una infraestructura con el desembolso inicial que esto conlleva, además de una conexión en local para su funcionamiento, opcionalmente podría hacerse uso de una VPN para acceder desde el exterior.


## Azure Active Directory
Es un servicio que aporta Microsoft para gestionar sus entornos empresariales pero en está ocasión está enfocado al mercado actual haciendo posible su uso en pequeñas y grandes empresas ya que no necesita un desembolso inicial por la inexistencia de infraestructura a diferencia de AD.
Al igual que AD, todos los recursos que lo forman corresponden a objectos, para trabajar con ellos se hace mediante la [API de Microsoft Graph](#microsoft-graph).

## Azure Functions
Es un servicio de Azure que nos permite ejecutar código de diversos lenguajes de programación en respuesta a determinados eventos sin necesidad de tener la infraestructura que ello implicaría. En otras palabras, lo que se conoce como Serverless. Gracias a esto, en CLAPS el cliente no tiene acceso directo en ningún momento a datos sensibles como son las credenciales o las claves de cifrado. 


## Azure Key Vault
Es un servicio de Azure que proporcina un almacenamiento seguro para pares de claves, secretos de aplicaciones y certificados. Estos pueden ser utilizados de forma segura por otros recursos o aplicaciones de la nube. Aporta gran seguridad a CLAPS ya que en ningún momento tenemos acceso a un par de claves, ni si quiera a la clave pública.

Se trabaja con un ID que corresponde a un par de claves, con este y los permisos adecuados para hacer uso del mismo, mediante la API de Key Vault podemos indicar la acción a realizar (cifrar, descifrar, firmar, etc).
El par de claves debe además estar configurado correctamente para permitir las acciones deseadas, de lo contrario la API nos devolvería un error.

Cada uno de los recursos que pueden ser almacenados en Key Vault tienen versiones, por lo que no será necesario crear nuevos recursos si queremos cambiar/actualizar un par de claves, simplemente crear una nueva versión y opcionalmente deshabilitar la versión anterior. Las versiones de los recursos pueden tener privilegios diferentes para cifrar, descrifrar, firmar, etc. Además de una fecha de activación y expiración.

## Microsoft Graph
Es el mecanismo por el cual podemos trabajar con los datos, su API es el único intermediario que existe para acceder a los datos de AAD. Su funcionamiento se basa en objetos los cuales tienen unas propiedades predefinidas, además de estas podemos añadir adicionalemente unas personalizadas que reciben el nombre de extensiones abiertas.

CLAPS hace uso de estas extensiones para el almacenamiento de claves en estas extensiones, ya que no añaden un costo adicional y aportan todo lo necesario. Todas las modificaciones de estas extensiones son realizadas desde una función y nunca desde el cliente, por lo que el cliente en ningún momento tiene acceso a los datos de AAD ni a las credenciales.

## ObjectID
Para identificar un objeto se usa el ObjectID, no se debe confundir con el DeviceID que si bien este indentifica a un equipo dentro del dominio, para trabajar con las extensiones abiertas de ese equipo es necesario el identificador de objecto.

## SID500
Es el homólogo al UID 0 de un sistema UNIX, es decir, si en un sistema unix el usuario con más privilegios del sistema es el que tiene como identificador de usuario 0, independientemente del nombre de esta cuenta, en sistemas Windows esto es el SID500, que corresponde al administrador local del equipo el cual siempre va a estar disponible independientemente del nombre que se le asigne a esta cuenta (Administrador, Administrator, etc) 