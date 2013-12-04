### 1. Instalación en clientes.

Dependiendo del tipo de cliente:

1) Para instalar en servidores de aula, thinclients y portátiles, añadir en las siguientes clases específicas: 

	/etc/puppet/manifests/classes/especifica-miniportatil-2011.pp
	/etc/puppet/manifests/classes/clase-especifica-squeeze.pp

  los includes a las clases:

       include “instala_controlies” 
       include “actualizaciones_controlies” 

  En el caso de que hayamos estádo probando las versiones anteriores de controlies liberadas el  pasado verano, también habria que incluir la clase que hace limpieza de scripts de dichas versiones:

       include “controlies_borrar_antiguos”

2) Para instalar en workstations, añadir:

       include “instala_controlies” 
       include “actualizaciones_controlies” 
       include “controlies_borrar_antiguos” (si fuera necesario)

  En la clase correspondiente para workstations, que puede estar en el servidor puppet principal o en el servidor puppet específico de workstations, según tengamos configurado el centro.

### 2. Configuración del seguimiento de trabajos de impresión.

* Las impresoras no se controlan por defecto, hay que configurar a mano las que queremos monitorizar. Para ello ir a la máquina donde queremos controlar la impresora y editar el fichero:

          /etc/cups/printers.conf

  añadiendo el prefijo **tea4cups://** como en los siguientes ejemplos:

          ...
          DeviceURI tea4cups://socket://192.168.1.100:9100
          ...
          DeviceURI tea4cups://usb://Samsung/ML-1210 

* Hay que tener cuidado con una cosa: si ponemos el filtro tea4cups en varias colas de impresión         conectadas en cascada a la misma impresora, en la contabilidad los trabajos apareceran  repetidos. El caso tipico es una impresora usb conectada a un PC y compartida hacia otros  PC. En ese caso el filtro tea4cups debe ponerse solamente en el PC conectado fisicamente a la impresora, no en todos los demás.

* En caso de impresoras especialmente complejas (que admitan impresión por doble cara, formatos A3, etc) es conveniente hacer pruebas (imprimiendo a doble cara, con varias copias, con acabado intercalado, etc) para verificar que se lleva bien la contabilidad. Tea4cups se limita a recoger la información que la pasa el driver CUPS para la impresora y enviarlo a controlies. Si el driver envía datos incorrectos (y es mas frecuente de lo que parece) la contabilidad será errónea. En ese caso la mejor solución es probar con otro driver distinto. En nuestra experiencia los drivers de OpenPrinting suelen dar mejores resultados en ese aspecto.

### 3. Otras configuraciones sobre los clientes.

* Los equipos envían un informe del estado del pkgsync y el puppet cada 57 minutos. Esta periodicidad se puede cambiar manualmente para un equipo concreto en el /etc/crontab del equipo, modificando:

           */57 * * * * root /usr/share/controlies-client/seguimiento_equipo 

* Desde los servidores de aula hay configurado un encendido general automático de revisión de los thinclients todas las mañanas a las 8:15. Esto puede cambiarse en el servidor NFS, en:

           /etc/puppet/modules/actualizaciones_controlies/manifests/init.pp

  cambiando la regla cron para poner la hora (o las horas) que queramos:

           cron { revision-matinal: 
             command => "/usr/share/controlies-client/despierta_thinclients", 
             user    => root, 
             hour    => 8, 
             minute  => 15 
           } 

