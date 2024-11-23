[Freenet](https://freenet.org/) es una red peer-to-peer para servicios descentralizados.

Creado por Ian Clarke, el mismo creador de [Hyphanet](https://github.com/bitxenia/.github/wiki/Hyphanet), es una plataforma nueva que busca ser una computadora descentralizada. Está hecha en Rust y utiliza WebAssembly para ejecutar las aplicaciones.

# Bases

Siguiendo las bases de Hyphanet, y a diferencia de IPFS, Freenet busca ser una *computadora* distribuida donde cada peer es capaz de ejecutar código que contenga estado el cual tendrá eventual consistencia con los demás peers. Parecido a su antecesor, un contrato puede cachearse en varios peers si este es lo suficientemente popular y dejará de cachearse si deja de serlo. 

# Contratos

La base de la comunicación de las aplicaciones distribuidas son los contratos. Estos contratos son código Rust compilado a WebAssembly donde una clase debe cumplir con la interfaz del contrato (`ContractInterface`). Este es encargado de mantener la consistencia del estado de la aplicación en los distintos peers.

# Comunicación

De momento una aplicación puede comunicarse con un contrato a través de un web socket. De esta forma se busca mantener el estado actualizado en la aplicación local ante un eventual cambio hecho por otro peer.


