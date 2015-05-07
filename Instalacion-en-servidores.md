###  1. Descarga del paquete y las tareas puppet. 

* Bajar el fichero controlies_X.Y.Z-N_all.deb desde https://github.com/manumora/controlies/tree/master/packages 
* Bajar las [tres tareas puppet](https://github.com/manumora/controlies/wiki/Tareas-puppet) desde https://github.com/manumora/controlies/tree/master/puppet.

Nota: para descargar desde el navegador web ficheros alojados en github hay que pulsar sobre el nombre del fichero y luego sobre la opción "Raw". Eso nos descargará el fichero en formato binario.

###  2. Servidor ldap.

* Precaución: hacer copia de seguridad de controlies tal como está instalado:

		cd /var/web2py/applications
		tar cfvz controlies.tgz controlies/*
		mv controlies.tgz /root/copia-controlies.tgz

* Instalar el paquete controlies_X.Y.Z-N_all.deb descargado en el paso 1.

		dpkg -i controlies_X.Y.Z-N_all.deb
		apt-get -f install

* Confirmar que en /etc/pkgsync/mayhave tenemos el paquete "python-yaml"

* Reiniciar apache2:

		/etc/init.d/apache2 restart

### 3. Servidor NFS.

* Para que el servidor puppet mande los informes a controlies, proceder a añadir en /etc/puppet/puppet.conf las siguientes líneas:

         [main] 
         ....... 
         reports=store,http 
         reporturl=http://ldap.vguadalupe/controlies/init/registro/actualizalogpuppet 
         [master] 
         ....
		
  **Precaución**: cambiar ldap.vguadalupe por el dominio que corresponda a tu centro.

* Instalar los modulos puppet descargados en el paso 1, dentro de /etc/puppet/modules. Debe quedar /etc/puppet/modules/ con los tres directorios siguientes:

            /etc/puppet/modules/instala_controlies
            /etc/puppet/modules/actualizaciones_controlies
            /etc/puppet/modules/controlies_borrar_antiguos

* Añadir los paquetes curl (en todos), controlies-client (en portatiles y workstations) y controlies-ltspserver (en servidores de aula) en los mayhave de pkgsync correspondientes a cada tipo de máquina. Normamente estos mayhaves están distribuidos por una tarea puppet desde el servidor nfs del centro.

* Reiniciar puppet (recordemos ya que se ejecuta mediante passenger, hay que reiniciar apache):

            /etc/init.d/apache2 restart

* Si hemos dado de alta mediante controlies portátiles para profesores, estos se insertan en el netgroup de ldap laptop-hosts. Para que estos portátiles puedan montar sus homes por NFS es necesario editar el /etc/exports que tenemos y quedarlo:

         home    @ltsp-server-hosts(rw,async,no_subtree_check) @workstation-hosts(rw,async,no_subtree_check,insecure) @server-hosts(rw,async,no_subtree_check) @laptop-hosts(rw,async,no_subtree_check)

  Nótese que hemos añadido @laptop-hosts(rw,async,no_subtree_check) a la configuración que tenemos por defecto.

### 4. Servidor puppet para workstations.

En el caso de que tengamos un servidor puppet independiente en un tercer servidor para los workstations del centro, hay que repetir sobre dicho servidor las acciones realizadas en el paso 3.

* Añadir en /etc/puppet/puppet.conf las siguientes líneas:

         [main] 
         ....... 
         reports=store,http 
         reporturl=http://ldap.vguadalupe/controlies/init/registro/actualizalogpuppet 
         [master] 
         ....
		
  **Precaución**: cambiar ldap.vguadalupe por el dominio que corresponda a tu centro.

* Instalar los modulos puppet descargados en el paso 1, dentro de /etc/puppet/modules. Debe quedar /etc/puppet/modules/ con los tres directorios siguientes:

            /etc/puppet/modules/instala_controlies
            /etc/puppet/modules/actualizaciones_controlies
            /etc/puppet/modules/controlies_borrar_antiguos

* Añadir los paquetes curl y controlies-client al mayhave que controle el pkgsync de los workstations, si lo hubiere:

            /etc/puppet/.....mayhave workstations.....

* Reiniciar puppet (recordemos ya que se ejecuta mediante passenger, hay que reiniciar apache):

            /etc/init.d/apache2 restart

### 5. Verificación de que funciona.

* Entrar en controlies a través de la interfaz web, como se ha hecho siempre.
* Entrar en las siguientes opciones de menú:
    * Gestión/Configuración: verificar que se puede configurar entre otras cosas una cuenta de correo para el envío de alertas. Un ejemplo de configuración de correo para usar gmail sería:

         http://microbuffer.wordpress.com/2012/03/28/enviar-email-con-python-y-gmail/

    * Base de Datos/Seguimiento/Seguimiento de usuarios, maquinas, thinclients e impresión. Ver que se puede entrar en las opciones y que aparecen los grid vacíos.

### 6. Actualizaciones. 

* En caso de que haya alguna nueva versión tanto de la parte servidora como de la parte cliente hay que proceder a descargarla(s) tal como se indica en el paso 1. 
* Si es de la parte servidora, se instala en el servidor ldap el nuevo paquete descargado:

		dpkg -i controlies_X.Y.Z-N_all.deb
		apt-get -f install

  Puede ser aconsejable reiniciar apache2 por si acaso.

		/etc/init.d/apache2 restart

* Si es de la parte cliente, se instalan en el servidor o servidores puppet las tareas puppet actualizadas, en la ruta /etc/puppet/modules, sobre los directorios:

            /etc/puppet/modules/instala_controlies
            /etc/puppet/modules/actualizaciones_controlies
            /etc/puppet/modules/controlies_borrar_antiguos

  Después solo queda esperar que los clientes vayan actualizándose automáticamente.

* En el caso de que haya instrucciones adicionales de configuración, se seguirán dichas instrucciones.