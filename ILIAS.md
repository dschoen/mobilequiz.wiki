
## Installation of ILIAS

### Requirements

* ILIAS does not work under php7.0 so php5.6 has to be installed:

`sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
sudo apt-get install php5.6 php5.6-mysql php5.6-xml php-gettext libapache2-mod-php5.6 
`
* in the php.ini 2 extensions have to be activated: `gd2` and `xst`


### Known Problems

**Problems with Log**
--> chech in the `initILIAS.php` that the whole path to the file is given (with filename!) and chack the rights to write into this folders