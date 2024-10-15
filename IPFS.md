[_InterPlanetary File System_](https://ipfs.tech/developers/) (IPFS) es un conjunto modular de protocolos para organizar y transferir datos que conforman un _file system_ descentralizado, siguiendo los principios del [_content addressing_](https://docs.ipfs.tech/concepts/glossary/#content-addressing) y _peer-to_peer networking_.

En esta sección no se va a entrar en detalle de cómo funciona IPFS, sino más bien en cómo podemos utilizar su ecosistema para la implementación y despliegue de las aplicaciones que venimos a analizar, aplicaciones comunitarias, distribuidas y descentralizadas, y en cómo estas se beneficiarían al usar IPFS.

# IPFS para aplicaciones comunitarias

La web que tenemos hoy en día funciona y lo hace muy bien. Para la gran mayoría de aplicaciones y sitios web, utilizar los servicios y protocolos actuales es lo más conveniente y sencillo. Sin embargo, en esta ocasión, nos enfocamos en un tipo específico de aplicaciones, aquellas que son comunitarias. Estas tienen otras necesidades y prioridades que la web actual no siempre es capaz de satisfacer de manera óptima.

El ecosistema de IPFS ofrece una alternativa a cómo se usa la web actual y a los protocolos tradicionales de transferencia y enrutamiento de datos, como es el caso de HTTP. Estos protocolos, basados en el direccionamiento por ubicación (_location-based addressing_), presentan problemas que van en contra de la naturaleza de las aplicaciones comunitarias, distribuidas y descentralizadas que buscamos analizar aquí.

El punto más importante, y el que mejor se alinea con la filosofía de estas aplicaciones comunitarias, es que IPFS es un protocolo **descentralizado** por naturaleza. La red de IPFS es abierta, distribuida y participatoria. No existe una entidad única que controle o sea dueña de IPFS; es un proyecto mantenido por la comunidad, donde cualquiera puede ser parte de su red.

Esta descentralización permite que no sea obligatorio depender de un servicio de terceros para el despliegue de aplicaciones, el cual puede tener un costo que no siempre es accesible. Potencialmente, las mismas personas que usan estas aplicaciones pueden donar parte del cómputo de su dispositivo para colaborar en mantenerlas activas, logrando así un despliegue distribuido y colaborativo. IPFS facilita esto a través del pin de archivos, donde un nodo puede optar por mantener permanentemente un archivo y compartirlo cuando sea necesario.

Por otro lado, gracias al content addressing, donde los datos se obtienen a través de su contenido y no por su ubicación, cada archivo tiene un _Content identifier_ (CID) único, ofreciendo una dirección permanente accesible desde múltiples localizaciones. Esto permite que las aplicaciones sean más resistentes a interrupciones de servicio y, más importante para este tipo de aplicaciones, sean más resistentes a la censura. A diferencia de _location-based addressing_, como es el caso de HTTP, donde la solicitud está atada directamente a la dirección _IP_ de un servidor físico y donde es mucho más fácil bloquearlo.

Sin embargo, no todo son ventajas. Generalmente, los sistemas distribuidos descentralizados son inherentemente ineficientes en su velocidad. La eficiencia es lo que se compromete a cambio de sus beneficios. Por esto y otras razones que veremos más adelante, IPFS no es la solución para todos los problemas, pero puede ser muy útil para las aplicaciones que puedan aprovecharse de sus beneficios y no se vean muy perjudicas por sus desventajas.

A continuación, exploraremos con mayor detalle las ventajas y desventajas de IPFS a través de ejemplos específicos de implementación, proporcionando además más detalles sobre su funcionamiento en estos casos.

# Casos de uso dentro de IPFS

Para analizar la viabilidad de IPFS como ecosistema para la implementación y despliegue de aplicaciones comunitarias, distribuídas y descentralizadas, se van a probar 3 distintos casos de uso, un sitio web estático, una enciclopedia colaborativa y una aplicación de comunicación en tiempo real. Estos casos de uso fueron seleccionados para ilustrar la versatilidad de IPFS en diferentes tipos de aplicaciones descentralizadas.

# Sitio web estático

Si bien un sitio web estático no es algo comunitario de por si, principalmente ya que carece de una interacción que pueda haber con los usuarios, nos es útil para introducir los conceptos que IPFS provee.

Los sitios web estáticos son uno de los principales casos de uso de IPFS. Estos se complementan muy bien con el _content addressing_, al no ser perceptibles a cambios por parte del usuario, su _Content identifier_ (CID) se mantiene y no requiere cambiar hasta que la página actualice su contenido.

Cualquiera puede publicar su sitio web en la red de IPFS a través de un nodo local de manera gratiuta y en tan solo unos minutos. IPFS provee un [simple tutorial](https://docs.ipfs.tech/how-to/websites-on-ipfs/single-page-website/) en su página de cómo realizarlo. Es por eso que acá no vamos a hacer énfasis en cómo hacerlo, sino en que implicaciones tiene y que alternativas existen para publicar en IPFS.

Al subir un archivo, puede ser un simple HTML por ejemplo, este se transforma en una representación de contenido direccionable mediante un _Content identifier_. Desde ese momento cualquierla de la red que quisiese podría obtenerlo buscandolo por su _CID_.

## Persistencia

Sin embargo hasta este momento no se asegura la persistencia del archivo y puede que deje de ser accesible luego de un tiempo. Algo muy importante de IPFS es que los nodos tratan a la data que guardan como una _cache_, significando que no hay ninguna garantía que la data va a seguir almacenandose. Es por esto que existe el _pinning_ que mencionamos anteriormente, "_pinear_" un archivo le dice al nodo que trate a esa data como esencial y que no la descarte. Entonces si "_pineamos_" el archivo HTML que subimos ya va a estar disponible siempre? No exactamente, ya que todavía depende de que nuestro nodo esté activo o que otros nodos que hayan accedido al archivo aún lo tengan en su cache para que otros puedan accederlo, y mejor aún sería que otros nodos "_pineen_" el archivo para aumentar aún más su disponibilidad.

Es por esto que si se desea que los datos queden disponibles sin necesidad que el nodo local esté activo existen opciones como los _pinning services_ o _collaborative clusters_, que actuan pinneando los archivos en múltiples nodos, aumentando no solo su disponibilidad sino también su distribución, la cual va a lograr que sea mucho más rápido el acceso a los archivos.

### Servicios de _pinning_
La manera más fácil de asegurarse que los datos estén disponibles y se persistan es usar un servicio de _pinning_. Estos servicios corren muchos nodos que _pinnean_ tus archivos, de esta manera ya no sería necesario contar con un nodo local que tenga los tenga.

Mirandolo desde el punto de vista de las aplicaciones comunitarias, estos servicios no van muy de la mano con su filosofía. Por un lado porque estos servicios no son gratis, ya que se están usando los nodos que ellos proveen, lo cual cuesta cómputo y espacio en disco. Y por otro lado, hasta más importante, que se pasa a depender de estos servicios, en escencia se está centralizando. Si por alguna razón el servicio dejara de "pinnear" los archivos, estos pueden perderse por completo y esto rompe completamente con la naturaleza de estas aplicaciones.

### Clusters colaborativos
Entonces si no podemos usar servicios de _pinning_ porque no se cuenta con dinero o no se quiere centralizar, que se puede utilizar ya que igualmente va a ser necesario que hayan nodos que "pinneen" los datos.

La alternativa son los cluster colaborativos. Estos son grupos de nodos de IPFS que actuan colaborativamente para "pinear" el contenido que se agregue al **cluster**, por uno o múltiples peers. Esto es muy poderoso, ya que podemos lograr que la propia gente elija colaborar con su nodo local para el "pinneo" de la aplicación. Logrando así, que potencialmente la propia gente que utiliza la aplicación sea la mantenga colaborativamente, perfecto para la filosofía de estas aplicaciones.

El problema de esta alternativa es que es muy poco utilizada, por lo tanto no existe actualmente una forma fácil de creación, seguimiento y descubrimiento de estos clusters. IPFS cuenta con una [página](https://collab.ipfscluster.io/) con algunos clusters de los cuales se puede colaborar, el problema es que estos clusters obligan a los nodos a "pinear" la totalidad de sus archivos, haciendolo poco conveniente.

## Acceso y mutabilidad
Al buscar un determinado archivo en IPFS lo que hace es buscarlo a través de su _CID_, el cual como dijimos es único. Esto funciona muy bien para cosas que no suelen cambiar, sin embargo en muchos casos, como este, no es así. Que una página sea estática no quiere decir que no pueda cambiar, el problema es que el _content addressing_ en IPFS es por su naturaleza **inmutable**. Cambiar un archivo haría que su _CID_ cambie, y por lo tanto también su _address_ para encontrarlo. Sería impráctico compartir un nuevo _CID_ cada vez que se actualice una página. Es por eso que con la ayuda de **_mutable pointers_** podemos compartir el _address_ del puntero una única vez y actualizarlo, al nuevo _CID_, cada vez que se haga un cambio.

### IPNS
El _InterPlanetary Name System_ (IPNS) es un sistema para crear estos punteros mutables a _CIDs_ conocidos como **_names_** o **_IPNS names_**. Estos **_IPNS names_** pueden considerarse como enlaces que pueden actualizarse con el tiempo, conservando al mismo tiempo la verificabilidad del _content addressing_.

### DNS Link
