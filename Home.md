# Installation
## Ubuntu
### Apache MysqL PHP
> aptitude install mysql-server mysql-client php5 libapache2-mod-php5 php5-mysql
### Clone Git
> cd /var/www/
> git clone http://github.com/Poil/CGraphz.git
### Post Installation
#### MySQL
> mysql -u root -p
> source /var/www/CGraphz/sql/cgraphz.sql
#### Configuration
Edit /var/www/CGraphz/config/config.php
Open your webbrowser and goto http://localhost/CGraphz

