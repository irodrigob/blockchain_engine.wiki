# Introducción / Introduction

La idea de hacer un motor en blockchain la llevo pensado desde hace tiempo después de haber leído algunos artículos de personas que lo habían implementado en ABAP. Pero mi idea era hacerlo en un sistema S/4 HANA usando BOPF. Y cuando por fin he tenido acceso a un S/4 HANA lo he implementado. / I have been thinking about building a blockchain engine for some time after reading some articles from people who had implemented it in ABAP. But my idea was to do it in an S/4 HANA system using BOPF. And when i have finally had access to an S/4 HANA i have implemented it.

El motivo para hacerlo en un S/4 HANA ha sido para aprender con un caso práctico como funciona los BOPF. Hasta ahora había hecho ejemplos para aprender pero al hacerlo en este sistema SAP ha sido un gran aprendizaje. / The reason for doing so in an S/4 HANA has been to learn with a case study how BOPF works. So far I had made examples to learn but doing so in this SAP system has been a great learning.

# Prerequisitos / Prerequisites

Todo el código esta desarrollado en un S/4 HANA, creo que funcionaría en un R/3 con versión 7.5x de ABAP. / All the code is developed in an S/4 HANA, I think it would work in an R/3 with version 7.5x of ABAP.

# Funcionamiento / Functioning

El proceso se basa en dos partes: / The process is based on two parts:

1. Todas las peticiones que se quieren incluir en el motor se deben de añadir previamente en un objeto que he llamado "request". Este se encargará de ir alimentado progresivamente el motor de blockchain




