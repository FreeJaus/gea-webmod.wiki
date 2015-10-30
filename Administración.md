## Contacto

| [[vps112366.ovh.net|http://vps112366.ovh.net]] | ftp | ssh | stmp | named | web | pop3 | imap | webmind |
|---|-----|-----|------|-------|-----|------|------|---------|
| `5.196.8.191` | 21  | 22  | 25   | 53    | 80  | 110  | 143  | 10000   |

Para ver si hay alguien conectado se puede utilizar el comando `w`. Con `wall <mensaje>` se muestra un mensaje en la shell de todos los usuarios que estén conectados. Para una mejor comunicación, también utilizamos el canal #freejaus de [[freenode|https://freenode.net/]]. Se puede acceder a través de su [[cliente web|http://webchat.freenode.net/]]

## SSH

### On the client:

```
# To create a key-pair
$ cd ~/.ssh
$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
  Enter file in which to save the key (/Users/you/.ssh/id_rsa): [Press enter]
  Enter passphrase (empty for no passphrase): [Type a passphrase]
  Enter same passphrase again: [Type passphrase again]
# To copy the public key to a host
$ ssh-copy-id [-i [identity_file]] [user@]machine [-p <port>]
```
```
# To connect to a host
$ ssh [<user>@]<machine> [-p <port>]
```
```
# To later change the passphrase
$ ssh-keygen -f <priv.key> -p
```
```
# To enter the passphrase just once per local login session
$ eval `ssh-agent -s`
$ ssh-add ~/.ssh/<priv.key>
```

### On the host:

```
# To edit the global configuration: /etc/ssh/sshd_config
```
```
# To overwrite authorized_keys
$ cat <your_key> >~/.ssh/authorized_keys
# To append to the end of authorized_keys
$ cat <your_key> >>~/.ssh/authorized_keys
```

### References

+ [OpenSSH Quick Reference](http://www.cheat-sheets.org/saved-copy/OpenSSH_quickref.pdf)
+ [GitHub Help: Generating SSH keys](https://help.github.com/articles/generating-ssh-keys/)
+ [Wikipedia: ssh-agent](https://en.wikipedia.org/wiki/Ssh-agent)
+ [linux.die.net: ssh-copy-id](http://linux.die.net/man/1/ssh-copy-id)

## Todo

### Individuales

* Confirmar configuración SSH para quitar acceso por contraseña [BU]

### Colectivas

* Cuentas de correo
* Listas de distribución
* Gestión de pedidos conjuntos (pads + cont?)
* Formularios inscripción socios (en .org)
* LaTeX para formularios y secretaría
* [[mod_rewrite|http://dev.antoinesolutions.com/apache-server/mod_rewrite]]
  * [[Bastionado de un servidor web Apache (I)|http://www.securityartwork.es/2012/02/22/bastionado-de-un-servidor-web-apache-i/]]
  * [[Bastionado de un servidor web Apache (II)|http://www.securityartwork.es/2012/04/11/bastionado-de-un-servidor-web-apache-ii/]]
* Copias de seguridad
* Quitar acceso por contraseña, después de confirmar BUNJ
* Inhabilitar _ftp_:21
* Warnings
  * wp-admin `/var/log/messages`
  * VirtualHosts arranque _httpd_
* ?Cambiar la shell a `/sbin/nologin` en `/etc/passwd`

* Revisar permisos
  * `/home/ovh/www`
  * `/home/etherpad-lite/www`

### Viernes tarde

* Etherpad
  * Configurar SSL
  * [[ep_linkify|https://nodejsmodules.org/pkg/ep_linkify]]
  * [[ep_sociallinks|https://nodejsmodules.org/pkg/ep_sociallinks]]
* Integración de usuarios
  * NEWS: mysql propia, usuario propio
  * PAD: mysql propia, usuario propio ([[Etherpad-lite HTTP-API|https://github.com/ether/etherpad-lite/wiki/HTTP-API]], [[ep_github|https://nodejsmodules.org/pkg/ep_github]])
  * WIKI: texto propia
  * FORJA: GitHub propia
  * KUDE: mysql propia, usuario propio
* NIDS e iptables
  * [[Squid Proxy Server|http://www.squid-cache.org/]] SSL/TLS MITM traffic redirection `iptables` rules:
    * ADD: `iptables -t NAT -A OUTPUT -p tcp -m owner --uid-owner 23 --destination port 443 -j REDIRECT --to-port 6666`
    * DELETE: `iptables -t NAT -D OUTPUT -p tcp -m owner --uid-owner 23 --destination port 443 -j REDIRECT --to-port 6666`
* Certificados
  * No tenemos certificado emitido por una CA
  * webmin permite firmar certificados, añadir autoridades, etc.
  * http://www.cacert.org/
  * Conocemos el hash para comprobar si el destino es el VPS
  * https://letsencrypt.org/

## Notes

* [[How to add a user and grant root privileges|http://www.liquidweb.com/kb/how-to-add-a-user-and-grant-root-privileges-on-centos-6-5/]]
* [[How to edit the sudoers file|https://www.digitalocean.com/community/tutorials/how-to-edit-the-sudoers-file-on-ubuntu-and-centos]]
* Cambiar posibilidades de acceso root: opción `PermitRootLogin` en `/etc/ssh/sshd_config`, `without-password` o `no` o `yes`
* Para acceder por _ssh_:22, añadir clave pública a `authorized_keys2` [600] en `~/.ssh` [775]
* Para evitar que otros usuarios accedan a la ~ del nuestro: chmod y quitar parámetros de others y, opcionalmente, group
* Las passwd de root no es la misma para todos los servicios
* Para intercambiar archivos entre el equipo y el VPS utilizar [[SFTP|http://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol]] ([[FileZilla|https://filezilla-project.org/]] lo soporta) o directamente el comando [[SCP|http://en.wikipedia.org/wiki/Secure_copy]]. También podemos utilizar un repositorio git como enlace (léase GitHub).
* Para poder hacer git push desde el VPS, generar un par de claves en el servidor y añadir la pública a GitHub. Si hemos configurado también acceso _ssh_ al VPS, tendremos en `~/.ssh/` una privada y dos públicas.
* Para la instalación de Dolibarr utilizar el formato `.zip` o `.tgz` en lugar del `.rpm`.
* [[Instalar|https://www.digitalocean.com/community/tutorials/how-to-install-etherpad-for-production-with-node-js-and-mysql-on-a-vps]] `etherpad-lite` como [[servicio|https://github.com/ether/etherpad-lite/wiki/How-to-deploy-Etherpad-Lite-as-a-service]]

### Gestión de múltiples dominios: BIND y Apache

Para obtener el conjunto de subdominios, redirecciones y reescrituras [[buscadas|https://github.com/FreeJaus/freejaus.github.io/wiki]], la gestión de los seis dominios que actualmente están contratados se reparte entre los servicios _named_ y _httpd_

http://www.digwebinterface.com

sobre la configuración de BIND
sobre los virtualhosts

virtual hosts
http://myjeeva.com/mapping-multiple-domain-into-single-instance-of-wordpress-installation.html
hay que arreglar el acceso a través de freejaus.com/news -> crear un virtualhost principal que cargue landing y otro virtualhost para administración?
http://wiki.centos.org/HowTos/Https

##Log
| Fecha | Descripción |
|---|---|
| 2014/11/06 | usuarios admin creados |
| 2014/11/07 | securizado acceso con shh, quitando acceso root |
| 2014/11/09 | cambiado inverso de `191.ip-5-196-8.eu` a `ns1.freejaus.com` |
| 2014/11/10 | creado grupo sudoers en lugar de `USERALIAS` y movidas las cuentas |
| 2014/11/11 | registrado `ns1.freejaus.com` |
| 2014/11/11 | todos los dominios gestionados mediante [[zonas|https://www.centos.org/docs/5/html/Deployment_Guide-en-US/s1-bind-zone.html]] en [[BIND|http://www.isc.org/downloads/bind/]] (servicio _named_ :53) |
| 2014/11/11 | añadidos todos los dominios al servidor DNS secundario `sdns2.ovh.net` |
| 2014/11/11 | apuntados todos los dominios (`,com`, `.es`, `.eu`, `.net`, `.info`, `.org`) a `ns1` y `sdns2`
| 2014/11/11 | Hasheada pass con [[htpasswd-generator|http://www.htaccesstools.com/htpasswd-generator/]] y añadida para acceso a monitorización |
| 2014/11/12 | Modificada la configuración de yum para que al borrar un paquete elimine también las dependencias (modificado `clean_requirements_on_remove=1` en `/etc/yum.conf` |
| 2014/11/12 | Añadidos [[VirtualHosts|http://httpd.apache.org/docs/2.2/vhosts/name-based.html]] para gestionar los dominios desde _httpd_ |
| 2014/11/13 | Añadido [[etherpad-lite|https://github.com/ether/etherpad-lite]] en `pad.freejaus.*` |
| 2014/11/14 | Instalado paquete `bash-completion` |
| 2014/11/14 | Retirado temporalmente `php-*5.3*` de `CentOS-Base.repo` en `/etc/yum.repos.d` para instalar `php-ldap`, dependencia de [[Dolibarr|http://www.dolibarr.es/]] |
| 2014/11/15 | Añadido `Dolibarr` en `core.freejaus.com` |
| 2014/11/16 | Después de probarlo, movido `Dolibarr` a [[kude.freejaus.org|http://kude.freejaus.org]] |
| 2014/11/16 | Añadidos usuarios base a `Dolibarr` (Presidencia, Secretaría, Tesorería, Vocalía y Cooperación) |
| 2014/11/16 | Añadida contabilidad correspondiente a PARTYHARD14 |
| 2014/11/17 | Reinstalado `etherpad-lite` como servicio |
| 2014/11/17 | Añadido `alias startservices='service webmin start && service etherpad-lite start'` |