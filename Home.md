# Introducción / Introduction

La idea de hacer un motor en blockchain la llevo pensado desde hace tiempo después de haber leído algunos artículos de personas que lo habían implementado en ABAP. Pero mi idea era hacerlo en un sistema S/4 HANA usando BOPF. Y cuando por fin he tenido acceso a un S/4 HANA lo he implementado. / I have been thinking about building a blockchain engine for some time after reading some articles from people who had implemented it in ABAP. But my idea was to do it in an S/4 HANA system using BOPF. And when i have finally had access to an S/4 HANA i have implemented it.

El motivo para hacerlo en un S/4 HANA ha sido para aprender con un caso práctico como funciona los BOPF. Hasta ahora había hecho ejemplos para aprender pero al hacerlo en este sistema SAP ha sido un gran aprendizaje. / The reason for doing so in an S/4 HANA has been to learn with a case study how BOPF works. So far I had made examples to learn but doing so in this SAP system has been a great learning.

# Prerequisitos / Prerequisites

Todo el código esta desarrollado en un S/4 HANA, creo que funcionaría en un R/3 con versión 7.5x de ABAP. / All the code is developed in an S/4 HANA, I think it would work in an R/3 with version 7.5x of ABAP.

# Funcionamiento / Functioning

El proceso se basa en dos partes: / The process is based on two parts:

1. Todas las peticiones que se quieren incluir en el motor se deben de añadir previamente en un objeto que he llamado "request". Este se encargará de ir alimentado progresivamente el motor de blockchain. / All requests that you want to include in the engine must be added previously in an object that I have called "request". This will be responsible for progressively fed the blockchain engine.

1. Motor blockchain. Se encarga de ir leyendo en paquetes las "request" para ir generando los bloques. / Blockchain engine. It is responsible for reading the "request" packages to generate the blocks.

## Objeto "Request" / "Request" object

Este objeto es un BOPF basado en un CDS. El motivo de hacerlo mediante un CDS ha sido: / This object is a BOPF based on a CDS. The reason for doing so through a CDS has been:

Aprender si un CDS/BOPF tiene la mismas capacidades que un BOPF normal. Y la conclusión es que un CDS/BOPF tiene limitaciones. / Learn if a CDS/BOPF has the same capabilities as a normal BOPF. And the conclusion is that a CDS/BOPF has limitations.

Para facilitar la llamada al BOPF se ha creado una clase helper que sirve para añadir peticiones nuevas y sirve para que el motor de blockchain pueda leer las peticiones. / To facilitate the call to the BOPF, a helper class has been created that serves to add new requests and serves so that the blockchain engine can read the requests.

La petición puede pasarse cualquier tipo de datos, si se le pasa una estructura o tabla interna esta se convierte a JSON. / The request can be passed any type of data, if an internal structure or table is passed it is converted to JSON.

Las peticiones se envian de una en una porque por cada petición se devuelve un ID único que permite hacer su siguiente en la cadena de bloques. / Requests are sent one at a time because for each request a unique ID is returned that allows you to do your next one in the blockchain.

Cuando se añade la petición es posible lanzar el proceso de blockchain. Este lanzamiento se realizará en un proceso de fondo a través de un programa. Aunque la clase helper tiene un método para lanzar el proceso manualmente, en online o en fondo. / When the request is added it is possible to launch the blockchain process. This launch will take place in a background process process through a program. Although the helper class has a method to launch the process manually, online or in the background.

## Motor blockchain / Engine blockchain

El motor blockchain es un BOPF normal que tiene tres nodos: / The blockchain engine is a normal BOPF that has three nodes:

1. ROOT(Cabecera) -> Contiene el ID de bloque y datos de creación, status del bloque y datos de creación y modificación del bloque





