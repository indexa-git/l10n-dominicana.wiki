## Contabilidad
### Gustavo Valverde, Erika Alejo
* ~~Corrección de Impuestos y Posiciones Fiscales~~
* ~~Creación de grupos de cuentas por defecto~~
* ~~Actualización de Catálogo de Cuentas.~~
* ~~PR para el Core~~

## Secuencias Fiscales
### Eneldo Serrata, Yasmany Castillo, Víctor Santos
* ~~Diseño para uso de campo ref en las facturas, en vez de campo number para los NCF~~ _by José Lopez_
* ~~Utilizar campo name, para número de la Factura Proveedor/Referencia Cliente~~ _by José Lopez_
* ~~Utilizar campo ref, para el NCF~~ _by José Lopez_
* Lógica Shop dentro del Diario
* Los Shops se relacionan a los Diarios de Venta y Compra (obligatorio si es Fiscal)
* A los usuarios se les puede asignar uno o varios Shop
* Compatible con Multicompañía
* Diseñar de wizard de Configuración Fiscal: Diarios Fiscales, Secuencias de Venta y Compra, Números Máximos, etc.
* Alertas de consumo del 80% de los comprobantes de un Shop

## Punto de Venta
### Francisco Peñaló, Kevin Akevinieron, Jorge Hernández
* Carga de Secuencia NCF de Diario de forma Offline
* Se utilizará la misma lógica del campo name (Main/XXX) para los NCF.
* Cada Punto de Venta debe tener su rango
* Validaciones para Shop Offline:
* No se puede utilizar en varios Diarios
* No debe chocar con el rango secuencia de otros shop, ni los que han sido utilizados.
* La secuencia debe bloquearse en el Backend mientras haya sesiones de POS abiertas.
* Para quitarlo offline, debe validar todo lo anterior.
* ~~Agregar la validación de Mod11 y Mod10 cuando no haya conexión a Internet para el RNC/Céd~~ _by Kevin_
* Permisos para emitir una Nota de Crédito en el POS

## Conexiones Externas
### Ramón Caraballo, Santos Marte, Asesoría: Eneldo Serrata
* Validación Local: Validación de RNC/Céd
* Failover de stdnum con api.marcos.do
* 1. Validar con stdnum
* 2. Validar con API Marcos (servidor local)
* Importador de Tasas del Banco Central desde el Excel del Banco Central para histórico y actuali•	zación diaria.
* Heredar el módulo de Currency de OCA para configuracióno	 de los bancos
* Solo agregar los bancos locales y conectar •	con API Marcos
* Carga de Información predeterminada: Listado de Bancos, Ciudades, etc.

## Documentación
### Pedro Nuñez, Miguel Tavárez
* Mkdocs para documentación
* Stepshot (Buscar Alternativa para Windows)
