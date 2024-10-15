[Hyphanet](https://www.hyphanet.org/index.html) es una plataforma peer-to-peer para publicar y comunicar, resistente a la censura y respetuosa de la privacidad.

Originalmente conocido como Freenet y creado como un trabajo profesional de fin de carrera por Ian Clarke, Hyphanet es una plataforma de software libre que permite compartir archivos, navegar y publicar sitios de forma anónima. Es descentralizado para hacerlo menos vulnerable a ataques, y de ser usado sólo con amigos lo hace difícil de detectar.

# Hyphanet para aplicaciones comunitarias

La plataforma se basa en conexiones por nodos que gestionan la información que hay en la red. Estos nodos pueden conectarse a una red abierta llamada Opennet en la cual las conexiones se harán con nodos de cualquier persona de cualquier parte del mundo. Por otro lado es posible configurar el nodo para que se conecte sólo con aquellas personas que uno conozca, creando así una red "privada" (o "darknet") en la que sólo personas de confianza puedan conectarse.

El contenido que se publica en los nodos permanece de forma encriptada y repartido en varias partes por distintos nodos. Siempre que un archivo sea solicitado el mismo será cacheado en los distintos nodos que lo soliciten.

No es posible "borrar" un archivo como tampoco es posible guardarlo a voluntad. Si un archivo no es suficientemente solicitado eventualmente no se puede recuperar más. Los nodos tampoco pueden elegir qué contenido (partes de un archivo) guardar o no ya que los mismos están encriptados. Si un archivo es subido por un nodo que no está disponible en este momento el archivo no se pierde porque ya fue distribuido por los demás nodos que estaban conectados a él.

Para acceder a un archivo es necesario conectarse a la red e ingresar el hash correspondiente.

# Casos de uso dentro de Hyphanet

A continuación se documenta la forma de deployar cada caso de uso en la plataforma Hyphanet.

## Sitio web estático

El caso más simple para empezar a conocer la plataforma.

Hyphanet posee un software propio para poder agregar sitios llamado [jSite](https://github.com/hyphanet/wiki/wiki/jSite). Con el mismo, basta con seguir las instrucciones en la [documentación oficial](https://www.hyphanet.org/pages/documentation.html). Una vez finalizada la creación del sitio, el programa devolverá un hash el cual será necesario para poder acceder al sitio.

<!-- Agregar imágenes del paso a paso -->

## Repositorio de conocimientos


## Mensajero en tiempo real



# Referencias

[Hyphanet - Introduction](https://github.com/hyphanet/wiki/wiki/Introduction)