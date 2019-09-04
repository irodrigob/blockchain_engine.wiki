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

Las peticiones se envían de una en una porque por cada petición se devuelve un ID único que permite hacer su seguimiento en la cadena de bloques. / Requests are sent one at a time because for each request a unique ID is returned that allows tracking in the blockchain.

Cuando se añade la petición es posible lanzar el proceso de blockchain. Este lanzamiento se realizará en un proceso de fondo a través de un programa. Aunque la clase helper tiene un método para lanzar el proceso manualmente, en online o en fondo. / When the request is added it is possible to launch the blockchain process. This launch will take place in a background process process through a program. Although the helper class has a method to launch the process manually, online or in the background.

### Objetos ABAP destacados / ABAP Featured Objects

* ZBC_DDL_REQUEST -> Es el CDS/BOPF que guarda las peticiones / It is the CDS / BOPF that saves the requests
  * El método ADD_REQUEST es el que permite añadir peticiones y poder lanzar el motor.
* ZCL_BC_HELPER_REQUEST -> Clase que facilita el acceso al BOPF / Class that facilitates access to the BOPF
* ZBC_R_GENERATE_REQUEST -> Programa que genera entradas dummys para poder probar el motor / Program that generates dummys inputs to be able to test the engine

## Motor blockchain / Engine blockchain

El motor blockchain es un BOPF normal que tiene tres nodos: / The blockchain engine is a normal BOPF that has three nodes:

1. ROOT(Cabecera/Header) -> Contiene el ID de bloque y datos de creación, status del bloque y datos de creación y modificación del bloque / Contains the block ID and creation data, block status and creation and modification data of the block
1. Block -> Contiene los datos del bloque, incluido el ID de petición para hacer el seguimiento. Además, a modo informativo se guarda la fecha/hora de inicio y fin de obtención del Proof at Work. / It contains the data of the block, including the request ID to track. In addition, the start/end date/time of obtaining the Proof at Work is saved for information purposes.
1. Log de ejecución/Execution log -> Cada vez que se lanza el motor se guarda fecha, hora y usuario de ejecución. Y además guarda el nombre del job y su ID si el motor esta en un proceso de fondo. / Each time the engine is launched, date, time and execution user are saved. And also save the name of the job and its ID if the engine is in the background.

Los pasos del motor, de manera resumida, son los siguientes: / The engine steps, in summary, are as follows:

1. El primer paso es bloquear todo el proceso, el motivo es que evitar que un id de petición se procese en dos blockchain distintos. / The first step is to block the entire process, the reason is to prevent a request id from being processed in two different blockchain.
1. Se busca el blockchain activo. Si no existe se crea, y además se añade el "genesis block" / The active blockchain is searched. If it does not exist, it is created, and the "genesis block" is added
1. Se añaden las peticiones al blockchain, cada bloque tiene un limite de peticiones, se eliminan las peticiones añadidas y se cambia el estado del blockchain a "En proceso", de esta manera ese cadena de valores no se tratará mientras esta en ejecución. / The requests are added to the block chain, each block has a limit of requests, the added requests are eliminated and the state of the blockchain is changed to "In process"
1.  Se desbloquea el proceso, ya que al tener estado "En proceso" ese blockchain no se podrá tratar. / The process is unlocked, since having "In process" status that blockchain cannot be processed.
1. Se ejecuta el cálculo del "proof at work". A partir de la primera petición añadida, es decir, si el blockchain tenía 5 peticiones y se añaden 2 peticiones, el cálculo será de las 2 peticiones añadidas. / The "proof at work" calculation is executed. From the first request added, that is, if the blockchain had 5 requests and 2 requests are added, the calculation will be of the 2 requests added.
1. Cuando termina el cálculo se mira si el número de bloque es inferior al límite. Si es así, se cambia el estado a "Activo"(se puede volver a procesar). Sino, se cambia el estado a "Completado". / When the calculation is finished, you can see if the block number is lower than the limit If so, the status is changed to "Active" (can be reprocessed). If not, then the state was changed to "Completed."
1. Se muestra un listado ALV con el resultado del proceso. / An ALV listing is shown with the result of the process.

En este caso se ha creado una clase helper que simplifica las llamadas al BOPF. / In this case, a helper class has been created that simplifies calls to the BOPF.

### Objetos ABAP destacados / ABAP Featured Objects

* ZBC_BO_BLOCKCHAIN -> Es el BOPF encargado de guardar los blockchain. Además, tiene habilitada una acción para poder hacer cálculo del "proof at work" / It is the BOPF in charge of saving the blockchain. In addition, you have an action enabled to calculate the "proof at work"
* ZCL_BC_HELPER_BLOCKCHAIN -> Clase que facilita el acceso al BOPF. / Class that facilitates access to the BOPF.
* ZCL_BC_BLOCKCHAIN -> Clase principal del proceso de blockchain. Es la clase que realiza la lectura de las peticiones(usando la clase ZCL_BC_HELPER_REQUEST), cambio de status, creación nuevos blockchain y lanzamiento del cálculo del "proof at work". Es la clase que se llama desde el lanzador del proceso de blockchain (ZBC_R_LAUNCH_BLOCKCHAIN) y el monitor de blockchain (ZBC_R_MONITOR_BLOCKCHAIN) / Main class of the blockchain process. It is the class that performs the reading of the requests (using the class ZCL_BC_HELPER_REQUEST), change of status, creation of new blockchain and launch of the calculation of "proof at work". It is the class that is called from the blockchain process launcher (ZBC_R_LAUNCH_BLOCKCHAIN) and the blockchain monitor (ZBC_R_MONITOR_BLOCKCHAIN)
  * El método ID_REQUEST_DATA_CHECK permite validar la integridad de datos de una petición. Se le pasa la petición y los datos, se calcula el "proof at work". Si el hash obtenido es igual al obtenido cuando se añadio el bloque entonces los datos son consistentes. / The ID_REQUEST_DATA_CHECK method allows you to validate the data integrity of a request. The request and the data are passed, the "proof at work" is calculated. If the hash obtained is equal to that obtained when the block was added then the data is consistent.
* ZBC_R_LAUNCH_BLOCKCHAIN -> Programa que se usa para lanzar el motor blockchain de forma online o en fondo. Es el programa que usa la clase ZCL_BC_HELPER_REQUEST para iniciar el proceso de cálculo. El programa muestra un listado ALV con el resultado de los bloques procesados. / Program used to launch the blockchain engine online or in the background. It is the program that uses the ZCL_BC_HELPER_REQUEST class to start the calculation process. The program shows an ALV list with the result of the blocks processed.
* ZBC_R_MONITOR_BLOCKCHAIN -> Programa que muestra un listado con los datos del blockchain. Se puede filtrar por los campos principales: id blockchain, id petición, etc. / Program that shows a list with the blockchain data. It can be filtered by the main fields: id blockchain, request id, etc.

## Objetos ABAP destacados / ABAP Featured Objects

* ZIF_BC_DATA -> Interfase con la configuración global del motor. / Interface with the global engine configuration.
* ZBC_ID_NUM -> Transacción que permite configurar el rango de números(transacción SNRO) / Transaction that allows setting the number range (SNRO transaction)

## Configuración del motor / Motor configuration

* Se ha creado el rango de números ZBC_ID_NUM con dos intervalos: / The number range ZBC_ID_NUM has been created with two intervals:
  * 01 -> Rango para las peticiones. Va del número 1000000000 al 4999999999. / Range for requests. It goes from the number 1000000000 to 4999999999.
  * 02 -> Rango para los blockchain. Va del número 5000000000 al 9999999999. / Range for blockchain. It goes from the number 5000000000 to 9999999999.
* Interface ZIF_BC_DATA
  * Constant CS_PROCESS_BC_CUSTO -> Se configura el programa que lanzará el motor en fondo/online y el nombre del job para el proceso de fondo. / You configure the program that will launch the engine in background/online and the name of the job for the background process.
  * Constant CS_PROCESS_BC_CUSTO -> Se configura como va a funcionar el motor de blockchain. Opciones que tiene: / It is configured how the blockchain engine will work. Options you have:
    * Número de bloques por cadena. / Number of blocks per chain.
    * Dato que se añade al "genesis block". / Data added to the "genesis block".
    * Algoritmo para obtener el HASH, se usa el SHA1. / Algorithm to obtain the HASH, the SHA1 is used.
    * Número de índice de bloque inicial. / Initial block index number.
    * Nonce inicial para el cálculo del HASH. / Initial nonce for the calculation of HASH.
    * Valor del "proof at work" esperado. Se compara que se igual al valor inicial del HASH obtenido. / Value of the expected "proof at work". It is compared to equal the initial value of the HASH obtained.

## Flujo del proceso / Flow of the process

En la siguiente imagen se explica el proceso completo del motor de blockchain: / The following image explains the complete blockchain engine process:

![Process flow](https://github.com/irodrigob/blockchain_engine/blob/master/docs/Process_Flow_blockchain.png)

## Objetos ABAP / ABAP Object

En la siguiente imagen se explica los objetos ABAP creados y como se relacionan entre ellos: / The following image explains the ABAP objects created and how they relate to each other:

![Abap Objects](https://github.com/irodrigob/blockchain_engine/blob/master/docs/Process_Flow_blockchain_Objetos_ABAP.png)