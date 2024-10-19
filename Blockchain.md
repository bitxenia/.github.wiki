# Ecosistema Blockchain - Sitio Web Estático

- Ethereum
- Ethereum Swarm
- Waku

## Smart Contracts

Una forma un tanto primitiva de deployar un sitio web es a través de un _smart contract_ en la blockchain de Ethereum. El _smart contract_ contiene el código HTML y CSS del sitio web almacenado como un string, y el usuario puede acceder a él a través de la blockchain. Sin embargo, esta no es una forma muy eficiente de deployar un sitio web, ya que los _smart contracts_ en Ethereum son muy costosos y lentos de ejecutar.

### Ventajas

- El smart contract es bastante fácil de crear.

### Desventajas

- Es costoso hacer actualizaciones sobre el sitio, puesto que hay que pagar _gas fees_ por cada una y se está utilizando la red Ethereum (que tiene un costo alto).
- Hay que analizar si se quisiera hacer un sitio ligeramente más complejo, que incluya recursos multimedia (como imágenes, videos, etc.) o el uso de Javascript (que en principio tendría que ir embebido en el HTML).
- No se puede acceder de forma nativa y directa con un navegador. Hay que crear un script que interactúe con la red de Ethereum (mediante web3.js en nuestro caso), y "pintar" el HTML dentro de otro para que el sitio pueda ser visto.

## Ethereum Swarm

Existe un proyecto llamado [Swarm](https://www.ethswarm.org/) que funciona de manera similar a IPFS, en el cuál se tiene un almacenamiento de archivos de forma descentralizada.

Un ejemplo del sitio web informativo estático deployado en Swarm es el siguiente:

https://gateway.fairdatasociety.org/bzz/aa67d1c4493681b2c13d6aaf1da898ebb73a896f11fffdc6e0b187d0cfc0e633/

aa67d1c4493681b2c13d6aaf1da898ebb73a896f11fffdc6e0b187d0cfc0e633 es el hash del directorio del sitio web y, en este caso, se está utilizando el gateway que provee [Fair Data Society](https://fairdatasociety.org/) para acceder a la red de Swarm.

También puede ser accedido de manera local levantando un nodo de Swarm y accediendo a:

http://127.0.0.1:1633/bzz/aa67d1c4493681b2c13d6aaf1da898ebb73a896f11fffdc6e0b187d0cfc0e633/

### Ventajas

- Los archivos pueden mantenerse por siempre (mientras que se paguen los _stamps_, que es lo que se necesita para subir archivos a la red).

### Desventajas

- El uso de la red tiene un costo monetario (a través del token BZZ).
