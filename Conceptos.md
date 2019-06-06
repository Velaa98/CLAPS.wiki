## LAPS
LAPS (Local Administrator Password Solution) es una solución de Microsoft para solventar el problema expuesto. Trabaja con Active Directory.
El funcionamiento es similar a CLAPS, gracias a un agente en los equipos se generan credenciales aleatoreas y son almacenadas en una propiedad oculta del equipo en LDAP. De modo que solo usuarios autorizados tienen acceso a las credenciales. 


## SLAPS
SLAPS (Serverless Administrator Password Solution) es una solución creada por [John Seerden](https://www.srdn.io/about/) como alternativa a LAPS si nos encontramos en un entorno en la nube.
En esta ocasión, en la nube no disponemos de LDAP, por lo que se opta por almacenar las credenciales como secretos de Azure Key Vault.
Si bien no es una solución perfecta en cuanto a seguridad, es una solución funcional que cumple la mayoría de las necesidades.


## LAPS vs SLAPS/CLAPS
LAPS está pensado para trabajar en local con Active Directory a diferencia de SLAPS o CLAPS, que están pensados para trabajar en la nube con Azure Active Directory. Debido al funcionamiento de AD y ADD, no es posible implementar LAPS en la nube sin hacer modificaciones en su funcionamiento.


## SLAPS vs CLAPS
Ambas soluciones tienen el mismo objetivo y funcionan de forma similar. SLAPS se ha centrado en dar una primera solución funcional como anteriormente se comentaba. Por otro lado CLAPS no se ha centrado en proporcionar una versión tan funcional, sino en llegar a ser una solución real al nivel que está LAPS, para ello en su desarrollo se centra en usar las opciones más viables en cuanto a seguridad / costos se refiere.  
Las primeras versiones de CLAPS han sido basadas en el funcionamiento de SLAPS.


## Active Directory


## Azure Active Directory


## Azure Functions
Es un servicio de Azure que nos permite ejecutar código de diversos lenguajes de programación en respuesta a determinados eventos sin necesidad de tener la infraestructura que ello implicaría. En otras palabras, lo que se conoce como Serverless. Gracias a esto, en CLAPS el cliente no tiene acceso directo en ningún momento a datos sensibles como son las credenciales o las claves de cifrado. 

## Azure Key Vault
Es un servicio de Azure que proporcina un almacenamiento seguro para claves, secretos de aplicaciones y certificados. Estos pueden ser utilizados de forma segura por otros recursos o aplicaciones de la nube. Principalmente su seguridad (respecto a las claves) parte del hecho de que en ningún momento tenemos acceso directo a un par de claves, ni si quiera a la clave pública.

Se trabaja con un ID que corresponde a un par de claves, con este y los permisos adecuados para hacer uso del mismo, mediante la API de Key Vault podemos indicar la acción a realizar (cifrar, descifrar, firmar, etc).
El par de claves debe además estar configurado correctamente para permitir las acciones deseadas, de lo contrario la API nos devolvería un error.


## Microsoft Graph


## ObjectID


## DeviceID


## SID500
