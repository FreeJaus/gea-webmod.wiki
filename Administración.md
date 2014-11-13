5.196.8.191
vps112366.ovh.net
ftp 21
ssh 22
stmp 25
named 53
web 80
pop3 110
imap 143
webmin 10000

usuarios admin creados 2014/11/06

el webmin tiene para firmar certificadosm añadir autoridades
cacert no para http
tiene nids, prefiero iptables

securizado acceso con shh, quitando acceso root 2014/11/07
como verificar si el destino es nuestro server
urge acceso a carpetas de otros usuarios chmod -> quitar parámetros de others

acceder a la estadisticas desde webmon con usuarios que no sean root
cómo copiar clave pública -> /etc/ssh/sshd_conf 
authorized_keys2 en ~/.ssh, 775 carpeta, 600 fichero
confirmar para quitar acceso por contraseña

cambiar la shell a /sbin/nologin en /etc/passwd 2014/11/09

cada cuenta de usuario pertenece a un grupo distinco

cambiado inverso de 191.ip-5-196-8.eu a ns1.freejaus.com 2014/11/09

listas de distribución

cómo gestionar múltiples dominios
passwd de root es diferente, depende del servicio

permisos a la carpeta .ssh 755 600
permisos a la carpeta de usuario
añadir claves para hacer commit a github

para intercambiar archivos entre nuestro equipo y el servidor utilizar scp o un repositorio git de enlace

subidos landing y wiki, revisar permisos

http://www.digwebinterface.com
http://webchat.freenode.net/

usuarios cambiados de grupo

todos los dominios gestionados por BIND (ns1.freejaus.com registrado)

authorized_keys2 para root
/etc/ssh/sshd_config PermitRootLogin without-password | no | yes

hasheador para .htpasswd online
http://www.htaccesstools.com/htpasswd-generator/

acabo de modificar yum para que al borrar un paquete borre sus dependencias
modificando el /etc/yum.conf con nano
clean_requirements_on_remove=1

virtual hosts
http://myjeeva.com/mapping-multiple-domain-into-single-instance-of-wordpress-installation.html
hay que arreglar el acceso a través de freejaus.com/news -> crear un virtualhost principal que cargue landing y otro virtualhost para administración?
http://wiki.centos.org/HowTos/Https

inhabilitar ftp

warning wp-admin

https://github.com/ether/etherpad-lite
http://willypchen.blogspot.com.es/2013/01/install-apache-for-etherpad-lite.html
https://github.com/ether/etherpad-lite/wiki/How-to-deploy-Etherpad-Lite-as-a-service -> da error al hacer service etherpad-lite start
https://www.digitalocean.com/community/tutorials/how-to-install-etherpad-for-production-with-node-js-and-mysql-on-a-vps

http://dev.antoinesolutions.com/apache-server/mod_rewrite

* Administración
  * VPS
    * Acceso y securización (user, shh, chmod...)
    * Dominios, subdominios y redirecciones (DNS, .htaccess, BIND...)

## Hard

http://www.parallella.org/pup/

## Enlaces

* http://www.liquidweb.com/kb/how-to-add-a-user-and-grant-root-privileges-on-centos-6-5/
* https://www.digitalocean.com/community/tutorials/how-to-edit-the-sudoers-file-on-ubuntu-and-centos