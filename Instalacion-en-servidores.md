###  1. Descarga del paquete y las tareas puppet. 

* Bajar el fichero controlies_X.Y.Z-N_all.deb desde https://github.com/manumora/controlies/tree/master/packages
* Bajar las [tres tareas puppet](https://github.com/manumora/controlies/wiki/Tareas-puppet) desde https://github.com/manumora/controlies/tree/master/puppet.

###  2. Servidor ldap.

* Precaución: hacer copia de seguridad de controlies tal como está instalado:

		cd /var/web2py/applications
		tar cfvz controlies.tgz controlies/*
		mv controlies.tgz /root/copia-controlies.tgz

* Instalar el paquete controlies_X.Y.Z-N_all.deb descargado en el paso 1.

		dpkg -i controlies_X.Y.Z-N_all.deb
		apt-get -f install

* Reiniciar apache2:

		/etc/init.d/apache2 restart

### 3. Servidor NFS.

* Para que el servidr puppet mande los informes a controlies, proceder a añadir /etc/puppet/puppet.conf  las siguientes líneas:

                [main] 
                ....... 
                reports=store,http 
                reporturl=http://ldap.vguadalupe/controlies/init/registro/actualizalogpuppet 
                [master] 
                ....
		
  **Precaución**: cambiar ldap.vguadalupe por el dominio que corresponda a tu centro.


### 4. Servidor puppet para workstations.
