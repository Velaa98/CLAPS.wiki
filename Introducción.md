En un entorno Windows cuando hablamos de un dominio implicamos la necesidad de un administrador para el mismo, damos por hecho que al ser una cuenta con altos privilegios dentro de la organización debe estar protegida correctamente. Al ser una única cuenta o un número límitado de ellas, no habría gran inconveniente en gestionar credenciales seguras y únicas para cada una de ellas.

Por otro lado también tenemos al administrador de cada equipo del dominio, y aquí es donde llega el problema: ¿Qué hacemos con las credenciales de estos administradores locales?

Son cuentas a las cuales los usuarios no deben tener acceso y para ello deben ser protegidas correctamente, para evitar un ataque con saltos laterales entre equipos descartamos la opción de una contraseña segura pero igual para todos los equipo. Con el mismo objetivo descartamos usar patrones que al ser averiguados por un atacante pueda de igual modo saltar lateralmente. Por ende, ¿cómo lo hacemos?.

## Identificación del problema

En un entorno Windows cuando hablamos de un dominio implicamos la necesidad de un administrador para el mismo, damos por hecho que al ser una cuenta con altos privilegios dentro de la organización, debe estar protegida correctamente.
Por otro lado también tenemos al administrador local de cada equipo unido al dominio, y aquí es donde llega el problema, ¿qué hacemos con las credenciales de estos administradores locales?.
Son cuentas a las cuales los usuarios no deben tener acceso y para ello deben ser protegidas, pero, ¿cómo?.

## ¿Cómo lo soluciona?

Al igual que LAPS, gestiona las credenciales de los administradores locales de los equipos del dominio de forma que solo aquellos usuarios autorizados tendrán acceso a ellas.

## ¿Es lo mismo CLAPS y LAPS?

No. Al igual que Azure Active Directory y Active Directory pueden parecer lo mismo pero no lo son, 

## ¿Es lo mismo CLAPS que SLAPS?

No exactamente. Si bien ambos comparten similitudes como el objetivo principal,


## Objetivos
Solucionar el problema comentado y por ende aumentar la seguridad del dominio gestionando las credenciales del administrador local de cada equipo unido al dominio,

 de forma que en ningún caso serán iguales ni tendrán una validez indefinida.
 de forma que serán aleatorias, cumpliendo una serie de requisitos previamente establecidos y con una validez límitada.


## ¿Qué es CLAPS?
Es mi propuesta para suplir una carencia real y presente en las empresas.
Es mi propuesta para suplir los objetivos establecidos.

## ¿Cómo funciona?
Es posible principalmente gracias a servicios en la nube como Azure Key Vault y Azure Functions.
Está desarrollado en su totalidad con PowerShell y su código está disponible para todos [aquí](https://github.com/Velaa98/CLAPS/tree/master#versiones)

## ¿Es para todos?
No. Sus potenciales clientes están muy bien delimitados.
No. Sus usos están muy bien delimitados.

#### ¿Para quién es?
Para aquellas empresas (que disponen)/(hacen uso) de Azure Active Directory y quieren las ventajas de LAPS en la nube.