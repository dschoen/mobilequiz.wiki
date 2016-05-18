## php_curl

`php_curl` has to be enabled.

1. Install `php_curl`: `sudo apt-get install php5.6-curl`
2. Enable: 
 * `sudo vim /etc/php/5.6/apache2/php.ini` 
 * remove ";" from ";extension=php_curl.dll"
3. restart: `sudo service apache2 restart`

## database character set should be utf8

The database character set should be `utf8`. And not UTF-8, or another writing.