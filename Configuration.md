## Configuration

### <a name="apache"></a> Apache

iep-printing-php requires that CORS be enabled. It is recommended that you only allow from your powerschool domain.

```
<Directory /var/www/iep-printing-php/public>
  ...
  Header set Access-Control-Allow-Origin "powerschool.schooldistrict.org"
  Header set Access-Control-Allow-Methods "GET,POST,HEAD,DELETE,PUT,OPTIONS"
  Header set Access-Control-Allow-Headers "Content-Type"
</Directory>
```

Since powerschool is loaded over https (requiring ssl), it is required that iep-printing-php also be loaded over https. So Apache needs to listen on port 443 and use valid SSL certificates. Consider using [letsencrypt](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-14-04) for you ssl certificate. Otherwise, upload your certificates onto the server and reference them in the apache configuration file for iep-printing-php something like this.

```
<IfModule mod_ssl.c>
  <VirtualHost _default_:443>
    ...
    ServerName iep-printing-php.yourschooldistrict.org

    DocumentRoot /var/www/iep-printing-php/public
    <Directory /var/www/iep-printing-php/public>
      AllowOverride All
    </Directory>

    SSLEngine on
    SSLCertificateFile /etc/apache2/ssl/iep-printing-php.cert
    SSLCertificateKeyFile /etc/apache2/ssl/iep-printing-php.key    
    ...
</IfModule>
```

### <a name="iep"></a> iep-printing-php

All the configuration options for for iep-printing-php should be located in a file named `.env` located in the root of iep-printing-php.

- Navigate to iep-printing-php. `cd /var/www/iep-printing-php`
- Make a copy of .env.example file. `cp .env.example .env`
- Generate a unique app key. `php artisan key:generate`

Now we can open the `.env` file and edit it's configuration values. Some of the lines in this file don't matter so I'll only go over just the important ones.

```sql
# since Powerschool uses Oracle Database this value should not be changed.
DB_CONNECTION=oracle

# Credentials to give iep-printing-php access to the PowerSchool database.
ORACLE_HOST=127.0.0.1
ORACLE_DATABASE=PowerSchool
ORACLE_USERNAME=admin
ORACLE_PASSWORD=secret
ORACLE_SERVICE_NAME=service_name

# Info for your school district. This is often used in printing.
IEP_DISTRICT_NAME=School District
IEP_DISTRICT_STREET=123 ABC Street
IEP_DISTRICT_CITY=New York
IEP_DISTRICT_STATE=New York
IEP_DISTRICT_ZIP=12345
IEP_DISTRICT_PHONE=555-555-5555
IEP_DISTRICT_FAX=555-555-5555

# this can be removed or commented out. if you have PDFs that you want used over
# the defaults specify where they are here.
IEP_FORMS_STORAGE_PATH=/full/path/to/storage/forms

# same goes for the blank PDFs. Can be the same as the value above.
IEP_BLANKS_STORAGE_PATH=/full/path/to/stored/blank/forms

# this can be removed or commented out. If you have a PDF Draft watermark
# file that you want used over the default, specify where it is here.
IEP_DRAFT_WATERMARK=/full/path/to/watermark/file/draft.pdf

# same goes for the copy watermark PDF.
IEP_COPY_WATERMARK=/full/path/to/watermark/file/copy.pdf

# some forms are built in html and then converted to a PDF. This is where the
# default html forms are rendered. `iep.html` refers to a folder path in this
# project at resources/views/iep/html. If you choose to override and build
# your own html version of forms specify where they live here. *Note that it
# would have to live somewhere within resources/views. Eg. if you put all the
# html rendering files in resources/views/my/overrides then you would
# specify this value as `my.overrides`.
IEP_HTML_RENDERER_PATH=iep.html

# The default is 75% aka 0.75. Higher the number, the more zoomed in the
# forms appear to be when they are rendered and converted to a PDF. I
# recommend keeping it at 0.75 for an ubuntu server. If you are hosting this
# on any machine that has a resolution higher than 800x600 then you will have
# to increase the zoom or else the text will be too small to read at this
# default.
IEP_HTML_RENDERER_ZOOM=0.75

# this is used for iep-printing-php to generate urls to FormBuilder forms.
# This is the base domain for your PowerSchool.
POWERSCHOOL_URL=https://powerschool.mydistrict.org/
```
