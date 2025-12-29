
# INSTALAR PHP 5.6 SOBRE DEBIAN 12
````
apt update
apt upgrade
apt install openssh-server -y
apt-get install curl -y
apt-get install libcurl  -y
apt-get install libcurl-dev  -y
apt install libcurl4-openssl-dev -y
apt install libcurl4-nss-dev -y
apt install libcurl4-gnutls-dev -y
apt-get install apache2 -y
apt install xmlsec1 -y
apt install apt-transport-https -y
apt install lsb-release -y
apt install ca-certificates -y
apt install wget -y
````

# DESCARGAR REPOSITORIOS PARA PHP5.6
````
wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
clear
nano /etc/apt/sources.list.d/php.list
En el archivo pegar:
deb https://packages.sury.org/php/ bookworm main
Guardar con ctrl + o 
Salir con crtl + x
````

# ACTUALIZAR E INSTALAR PHP 5.6 Y OTRAS DEPENDENCIAS
````
apt update
apt install -y php5.6
apt install php5.6-curl -y
apt install php5.6-gd -y
apt install php5.6-imagick -y
apt install php5.6-imap -y
apt install php5.6-xmlrpc -y
apt install php5.6-xsl -y
apt install php5.6-xml -y
apt install php5.6-json -y
apt install mcrypt -y
apt install php5.6-mcrypt -y
apt install php5.6-mbstring -y
apt install mariadb-server -y
apt install mariadb-client -y
apt install php5.6-mysql -y
apt install git -y
apt install certbot -y
apt install python3-certbot-apache -y
a2enmod ssl
a2enmod php5.6
a2ensite default-ssl
systemctl reload apache2
````


