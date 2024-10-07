[_InterPlanetary File System_](https://ipfs.tech/developers/) (IPFS) es un conjunto modular de protocolos para organizar y transferir datos que conforman un _file system_ descentralizado, siguiendo los principios del [_content addressing_](https://docs.ipfs.tech/concepts/glossary/#content-addressing) y _peer-to_peer networking_.

En esta sección no se va a entrar en detalle de cómo funciona IPFS, sino más bien en cómo podemos utilizar su ecosistema para la implementación y despliegue de las aplicaciones que venimos a analizar, aplicaciones comunitarias, distribuidas y descentralizadas, y en cómo estas se beneficiarían al usar IPFS.

# IPFS para aplicaciones comunitarias

La web que tenemos hoy en día funciona y lo hace muy bien. Para la gran mayoría de aplicaciones y sitios web, utilizar los servicios y protocolos actuales es lo más conveniente y sencillo. Sin embargo, en esta ocasión, nos enfocamos en un tipo específico de aplicaciones, aquellas que son comunitarias. Estas tienen otras necesidades y prioridades que la web actual no siempre es capaz de satisfacer de manera óptima.

El ecosistema de IPFS ofrece una alternativa a cómo se usa la web actual y a los protocolos tradicionales de transferencia y enrutamiento de datos, como es el caso de HTTP. Estos protocolos, basados en el direccionamiento por ubicación (_location-based addressing_), presentan problemas que van en contra de la naturaleza de las aplicaciones comunitarias, distribuidas y descentralizadas que buscamos analizar aquí.

El punto más importante, y el que mejor se alinea con la filosofía de estas aplicaciones comunitarias, es que IPFS es un protocolo **descentralizado** por naturaleza. La red de IPFS es abierta, distribuida y participatoria. No existe una entidad única que controle o sea dueña de IPFS; es un proyecto mantenido por la comunidad, donde cualquiera puede ser parte de su red.

Esta descentralización permite que no sea obligatorio depender de un servicio de terceros para el despliegue de aplicaciones, el cual puede tener un costo que no siempre es accesible. Potencialmente, las mismas personas que usan estas aplicaciones pueden donar parte del cómputo de su dispositivo para colaborar en mantenerlas activas, logrando así un despliegue distribuido y colaborativo. IPFS facilita esto a través del pin de archivos, donde un nodo puede optar por mantener permanentemente un archivo y compartirlo cuando sea necesario.

Por otro lado, gracias al content addressing, donde los datos se obtienen a través de su contenido y no por su ubicación, cada archivo tiene un Content identifier (CID) único, ofreciendo una dirección permanente accesible desde múltiples localizaciones. Esto permite que las aplicaciones sean más resistentes a interrupciones de servicio y, más importante para este tipo de aplicaciones, sean más resistentes a la censura. A diferencia de _location-based addressing_, como es el caso de HTTP, donde la solicitud está atada directamente a la dirección _IP_ de un servidor físico y donde es mucho más fácil bloquearlo.

Sin embargo, no todo son ventajas. Generalmente, los sistemas distribuidos descentralizados son inherentemente ineficientes en su velocidad. La eficiencia es lo que se compromete a cambio de sus beneficios. Por esto y otras razones que veremos más adelante, IPFS no es la solución para todos los problemas, pero puede ser muy útil para las aplicaciones que puedan aprovecharse de sus beneficios y no se vean muy perjudicas por sus desventajas.

A continuación, exploraremos con mayor detalle las ventajas y desventajas de IPFS a través de ejemplos específicos de implementación, proporcionando además más detalles sobre su funcionamiento en estos casos.

# Casos de uso dentro de IPFS

Para analizar la viabilidad de IPFS como ecosistema para la implementación y despliegue de aplicaciones comunitarias, distribuídas y descentralizadas, se van a probar 3 distintos casos de uso, un sitio web estático, una enciclopedia colaborativa y una aplicación de comunicación en tiempo real. Estos casos de uso fueron seleccionados para ilustrar la versatilidad de IPFS en diferentes tipos de aplicaciones descentralizadas.

## Sitio web estático

- Hablar de DNS, explicar cómo funcionan los dominios en IPFS y mencionar proyectos como ENS (Ethereum Name Service) o Unstoppable Domains, que ofrecen alternativas para el direccionamiento en la web descentralizada.
- Hablar de tecnologias compatibles para el desarrollo de código.
- Hablar de como deployar pagina simple de 1 archivo o múltiples
- Hablar de Fleek y por qué tiene desventajas "centralizadas"
- Hablar de servicios de pinneo y sus contrapartes comunitarias
- Hablar de limitaciones en actualización de contenidos y que alternativas hay
- Hablar de content addressing en este contexto indicando cómo el CID reemplaza las URLs tradicionales.

