### 1. Instalación en clientes.

* Para instalar en servidores de aula, thinclients y portátiles, añadir en las siguientes clases específicas:

       /etc/puppet/manifests/classes/especifica-miniportatil-2011.pp
       /etc/puppet/manifests/classes/clase-especifica-squeeze.pp


los includes a las clases:

       include “instala_controlies” 
       include “actualizaciones_controlies” 

En el caso de que hayamos estádo probando las versiones anteriores de controlies liberadas el  pasado verano, también habria que incluir la clase que hace limpieza de scripts de dichas versiones:

       include “controlies_borrar_antiguos”

* Para instalar en workstations, añadir:
 
       include “instala_controlies” 
       include “actualizaciones_controlies” 
       include “controlies_borrar_antiguos”

En la clase correspondiente para workstations, que puede estar en el servidor puppet principal o en el servidor puppet específico de workstations, según tengamos configurado el centro.

### 2. Configuración del seguimiento de trabajos de impresión.


### 3. Otras configuraciones para afinar.
