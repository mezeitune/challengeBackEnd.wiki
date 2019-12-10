Se tomo el euro como base para convertir cambios de moneda dado que el servicio fixer posee esta moneda como default y si se quiere consultar con base en dolares se debe pagar otro plan

Las distancias son guardadas en un repositorio con el uso de un bloque sincrónico para guardar nueva información. Esto se hace en memoria , es decir que si se apaga la aplicacion y se vuelve a prender ya no estará la información vieja.

Para el único client que se construyo un facade fue para fixer, dado el formato de respuesta que daba en formato de mapa , para facilitar el acceso al dato de la cotización al service. Para los demás servicios no se considero necesario

Actualmente esta pusheada en el repositorio una de las api keys que se uso para un client (Fixer), esto se eligió ponerlo en un archivo de configuración dado que para un entorno productivo sea mas fácil ponerlo como un ignorable para git , y que el entorno de cloud ya sepa como usar esta key sin que este expuesta al publico