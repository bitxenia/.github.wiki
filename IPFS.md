[_InterPlanetary File System_](https://ipfs.tech/developers/) (IPFS) es un es un conjunto modular de protocolos para organizar y transferir datos que conforman un _file system_ descentralizado, siguiendo los principios del [_content addressing_](https://docs.ipfs.tech/concepts/glossary/#content-addressing) y _peer-to_peer networking_.

En esta sección no se va a entrar en detalle de cómo funciona IPFS, sinó más bien en cómo podemos utilizar su ecosistema para la implmentación y despliegue de las aplicaciones que venimos a analizar, aplicaciones comunitarias, distribuídas y descentralizadas.

# IPFS para aplicaciones comunitarias

El ecosistema de IPFS nos ofrece una alternativa a utilizar la web actual y protocolos existentes de representación, transferencia y enrutamiento de datos, como es el caso de _HTTP_. En el cual existen problemas que atentan contra la naturaleza de este tipo de aplicaciones.

Su punto más importante y que más se acemeja a la filosofía de este tipo de aplicaciones es que es un protocolo **descentralizado** por naturaleza. La red de IPFS es abierta, distribuída y participatoría. No existe una entidad única que controle o sea dueña de IPFS; sinó que es un proyecto mantenido por la comunidad y donde cualquiera puede ser parte de su red.

Esto último permite que no sea obligatorio depender de un servicio de terceros para el despliegue de aplicaciones, el cual tiene un costo que no siempre puede accederse, sinó que potencialmente sea la misma gente que las usa, donando parte del cómputo de su dispositivo, las que colaboren a mantener desplegada la aplicación. Logrando así un despliegue distribuído y colaborativo. IPFS nos permite esto a través del _pin_ de archivos, donde un nodo puede optar por mantener permanentemente un determinado archivo, y así poder compartirlo cuando se lo necesite.

Por otro lado, gracias al _content addressing_, donde los datos se obtienen a través de su contenido y no por su ubicación, cada archivo tiene un _Content identifier_ (CID) único. Ofreciendo una dirección permamente accesible desde múltiples localizaciones. Permitiendo así ser resistente a interrupciones de servicio; o más importante para este tipo de aplicaciónes, más resistente a la censura. A diferencia de _location-based addressing_, como es el caso de _HTTP_, donde la solicitud está atada directamente a la dirección _IP_ de un servidor físico y donde es mucho más fácil bloquearlo.

Sin embargo, no todo son ventajas. Generalmente, los sistemas distribuidos descentralizados son inherentemente ineficientes. La eficiencia es lo que se compromete a cambio de los beneficios mencionados. Por eso, IPFS no es la solución para todos los problemas, pero puede ser muy útil cuando se aprovechan estos beneficios. Hablaremos más en detalle de las ventajas y desventajas viendo ejemplos especificos de implementación a continuación.

# Casos de uso dentro de IPFS

Para analizar la viabilidad de IPFS como ecosistema para la implementación y despliegue de aplicaciones comunitarias, distribuídas y descentralizadas, se van a probar 3 distintos casos de uso, un sitio web estático, una enciclopedia colaborativa y una aplicación de comunicación en tiempo real.

## Sitio web estático

- Hablar de DNS
- Hablar de tecnologias compatibles
- Hablar de como deployar pagina simple de 1 archivo o múltiples
- Hablar de Fleek y por qué tiene desventajas "centralizadas"
- Hablar de servicios de pinneo y sus contrapartes comunitarias
- 

