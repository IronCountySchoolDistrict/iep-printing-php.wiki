## Installation

#### <a name="server-requirements"></a> Server requirements
- Apache2 or Nginx
- PHP 7.0+
- [Oracle Database InstantClient 12c](http://www.oracle.com/technetwork/database/features/instant-client/index-097480.html)
- [pdftk](https://www.pdflabs.com/tools/pdftk-server/)
- [wkhtmltopdf](http://wkhtmltopdf.org/)
- [git](https://git-scm.com/)
- [composer](https://getcomposer.org/)
- alien (to install .rpm packages)
- curl

#### <a name="fresh"></a> Fresh Server (assuming Ubuntu)

```bash
# install apache
sudo apt-get update
sudo apt-get install apache2

# install php7.0
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
sudo apt-get install php7.0

# install misc needed packages
sudo apt-get install php7.0-dev php7.0-mcrypt php7.0-mbstring php7.0-xml alien pdftk git curl libaio1

# install composer
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer

# install wkhtmltopdf.
# this assumes you're on ubuntu 14.04 64bit server. may need to find the link to a different package if you're on something else
curl -O http://download.gna.org/wkhtmltopdf/0.12/0.12.2.1/wkhtmltox-0.12.2.1_linux-trusty-amd64.deb
sudo dpkg -i --force-depends *.deb
sudo apt-get install -f
```

#### <a name="oracle-instantclient"></a> Oracle InstantClient

Head to [oracle's site](http://www.oracle.com/technetwork/topics/linuxx86-64soft-092277.html) and download the rpm packages `Instant Client Package - Basic` and `Instant Client Package - SDK`.

Get those onto your server via scp, sftp, etc.

On the server navigate to where you put those files and install them using alien.

```bash
# install oracle instantclient
# replace version if you yours is different
sudo alien -i oracle-instantclient12.1-basic-12.1.0.2.0-1.x86_64.rpm
sudo alien -i oracle-instantclient12.1-devel-12.1.0.2.0-1.x86_64.rpm

# install php oci8 module to work with instantclient
sudo pecl install oci8
# enable the oci8 module for apache2
sudo sed -i "/Use with Oracle Database 12c Instant Client/aextension=oci8.so" /etc/php/7.0/apache2/php.ini
# enable the oci8 module for the command line
sudo sed -i "/Use with Oracle Database 12c Instant Client/aextension=oci8.so" /etc/php/7.0/cli/php.ini

sudo service apache2 restart
```

#### <a name="clone"></a> Install iep-printing-php

```bash
cd /var/www
sudo git clone https://github.com/IronCountySchoolDistrict/iep-printing-php.git iep-printing-php

cd iep-printing-php
sudo composer install

echo "you did it!"
```
