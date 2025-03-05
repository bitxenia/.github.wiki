[Freenet](https://freenet.org/) es una red peer-to-peer para servicios descentralizados, sin censura, en donde los usuarios tengan el control del contenido.

Creado por Ian Clarke, el mismo creador de [Hyphanet](https://github.com/bitxenia/.github/wiki/Hyphanet), es una plataforma nueva que busca ser una computadora descentralizada en reemplazo de servidores centralizados. Está hecha en Rust y utiliza WebAssembly para ejecutar las aplicaciones.

# Bases

Siguiendo las bases de Hyphanet, y a diferencia de IPFS, Freenet busca ser una _computadora_ distribuida donde cada peer es capaz de ejecutar código que contenga estado el cual tendrá eventual consistencia con los demás peers. Parecido a su antecesor, un contrato puede cachearse en varios peers si este es lo suficientemente popular y dejará de cachearse si deja de serlo.

# Arquitectura

## Key-value

Freenet es un _global key-value store_ que se basa en la idea del _small-world routing_ para la descentralización y escalabilidad. Las _keys_ son código WebAssembly en dónde se especifican:

1. Qué valores están permitidos en la _key_.
2. Bajo qué circunstancias el valor puede ser modificado.
3. Cómo se puede sincronizar el valor eficientemente entre los _peers_ de la red.

## Contracts

La base de la comunicación de las aplicaciones distribuidas son los _contracts_. Estos _contracts_ son código Rust compilado a WebAssembly donde una clase debe cumplir con la interfaz del contrato (`ContractInterface`). Este es encargado de mantener la consistencia del estado de la aplicación en los distintos peers. Está pensado para que la actualización sea eficiente de modo que los _contracts_ se actualizan en base a las diferencias.

### Contracts vs Smart Contracts

|                                                      |  Contracts (Freenet)  |    Smart Contracts     |
| :--------------------------------------------------: | :-------------------: | :--------------------: |
|                   Descentralizado                    |          Si           |           Si           |
|                  ¿Mantiene estado?                   |          Si           |           Si           |
|       ¿Puede ejecutar código arbitrariamente?        | Si (limitación local) | Si (limitación global) |
| ¿Se distribuye el estado entre distintas instancias? |          Si           |           No           |
|                        ¿Pago?                        |          No           |           Si           |

## Comunicación

De momento una aplicación puede comunicarse con un contrato a través de un web socket. De esta forma se busca mantener el estado actualizado en la aplicación local ante un eventual cambio hecho por otro peer.

## Diferencias con Hyphanet

- Funcionalidad: Hyphanet es un _disco duro_ descentralizado mientras que Freenet busca ser una _computadora_ descentralizada.
- Intercacción en tiempo real: Freenet permite a los usuarios subscribirse a los datos y ser notificado inmediatamente ante algún cambio del mismo. Esencial para aplicaciones de chat o interacción en tiempo real.
- Lenguaje de programación: Hyphanet fue desarrollado en Java. Freenet está implementado en Rust haciéndolo más eficiente y pudiéndose integrar mejor a los distintos SO (Windows, Mac, Android, MacOS, etc).
- Transparencia: Freenet está pensado como un posible reemplazo a World Wide Web.
- Anonimato: La versión anterior fue diseñada con foco en el anonimato. La nueva versión no ofrece esta opción _out of the box_ sin embargo es posible crear un sistema por encima que provea cierta anonimidad.

# Conclusiones

Si bien la idea del ecosistema es la que más se acerca a nuestra visión, pasado el mes de febrero y aún sin una versión estable y funcional para utilizar, se decidió activar el plan de contingencia planeado. Dicho plan consiste en descartar el ecosistema de Freenet y agregar preguntas de evaluación (respecto a la performance) a los demás ecosistemas donde sí se pudo desarrollar los casos de uso.

# Referencias

- [Freenet FAQ](https://freenet.org/faq/)
- [Small-World Routing](https://en.wikipedia.org/wiki/Small-world_routing)
- [What Are Smart Contracts on the Blockchain and How Do They Work?](https://www.investopedia.com/terms/s/smart-contracts.asp)
- [solidity - what are the technological limits of a smart contract?](https://ethereum.stackexchange.com/questions/93423/what-are-the-technological-limits-of-a-smart-contract)
- [Freenet Network Topology](https://docs.freenet.org/architecture/p2p-network.html?highlight=limit#establishing-neighbor-connections)
