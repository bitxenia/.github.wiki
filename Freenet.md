[Freenet](https://freenet.org/) es una red peer-to-peer para servicios descentralizados, sin censura, en donde los usuarios tengan el control del contenido.

Creado por Ian Clarke, el mismo creador de [Hyphanet](https://github.com/bitxenia/.github/wiki/Hyphanet), es una plataforma nueva que busca ser una computadora descentralizada en reemplazo de servidores centralizados. Está hecha en Rust y utiliza WebAssembly para ejecutar las aplicaciones.

# Bases

Siguiendo las bases de Hyphanet, y a diferencia de IPFS, Freenet busca ser una *computadora* distribuida donde cada peer es capaz de ejecutar código que contenga estado el cual tendrá eventual consistencia con los demás peers. Parecido a su antecesor, un contrato puede cachearse en varios peers si este es lo suficientemente popular y dejará de cachearse si deja de serlo. 

# Arquitectura

## Key-value

Freenet es un *global key-value store* que se basa en la idea del *small-world routing* para la descentralización y escalabilidad. Las *keys* son código WebAssembly en dónde se especifican:
1. Qué valores están permitidos en la *key*.
2. Bajo qué circunstancias el valor puede ser modificado.
3. Cómo se puede sincronizar el valor eficientemente entre los *peers* de la red.

## Contratos

La base de la comunicación de las aplicaciones distribuidas son los contratos. Estos contratos son código Rust compilado a WebAssembly donde una clase debe cumplir con la interfaz del contrato (`ContractInterface`). Este es encargado de mantener la consistencia del estado de la aplicación en los distintos peers. Está pensado para que la actualización sea eficiente de modo que los contratos se actualizan en base a las diferencias.

## Comunicación

De momento una aplicación puede comunicarse con un contrato a través de un web socket. De esta forma se busca mantener el estado actualizado en la aplicación local ante un eventual cambio hecho por otro peer.

# Referencias
[Freenet FAQ](https://freenet.org/faq/)
[Small-World Routing](https://en.wikipedia.org/wiki/Small-world_routing)