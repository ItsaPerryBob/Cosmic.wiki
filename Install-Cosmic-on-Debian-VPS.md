Installation Debian 9, Morningstar Arcturus & Catalogue Cosmic
devraizer edited this page 29 days ago · 17 revisions

Introduction

The LEMP software stack is a group of software that can be used to serve dynamic web pages and web applications. The name “LEMP” is an acronym that describes a Linux operating system, with an (E)Nginx web server. The backend data is stored in a MariaDB database and the dynamic processing is handled by PHP.

In this guide, you’ll install a LEMP stack on a Debian 10 server using MariaDB with Arcturus Morningstar/Catalogue & Cosmic
Step 1 — Installing the Nginx Web Server

In order to serve web pages to your site visitors, we are going to employ Nginx, a popular web server which is well known for its overall performance and stability.

All of the software you will be using for this procedure will come directly from Debian’s default package repositories. This means you can use the apt package management suite to complete the installation.

$ sudo apt update

Step 2 — Installing MariaDB

Now that you have a web server up and running, you need to install the database system to be able to store and manage data for your site.

$ sudo apt install mariadb-server
$ sudo mysql_secure_installation

$ sudo mariadb

For increased security, it’s best to have dedicated user accounts with less expansive privileges set up for every database, especially if you plan on having multiple databases hosted on your server. To demonstrate such a setup, we’ll create a database named example_database and a user named example_user, but you can replace these names with different values. To create a new database, run the following command from your MariaDB console:

MariaDB [(none)] =>

    CREATE DATABASE example_database;
    GRANT ALL ON example_database.* TO 'example_user'@'localhost' IDENTIFIED BY 'password' WITH GRANT OPTION;
    FLUSH PRIVILEGES;
    exit;

Step 3 — Installing PHP

You have Nginx installed to serve your content and MySQL installed to store and manage your data. Now you can install PHP to process code and generate dynamic content for the web server.

$ sudo apt update
$ sudo sudo apt upgrade -y && sudo reboot

$ sudo apt -y install lsb-release apt-transport-https ca-certificates 
$ sudo wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
$ echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list
$ sudo apt upgrade

To install the php-fpm and php-mysql packages, run:

$ sudo apt-get install nginx php7.4-fpm
$ sudo apt install php7.4-common php7.4-mysql php7.4-xml php7.4-xmlrpc php7.4-curl php7.4-gd php7.4-imagick php7.4-cli php7.4-dev php7.4-imap php7.4-mbstring php7.4-opcache php7.4-soap php7.4-zip php7.4-intl -y

Check if PHP7.4 is succesfully installed

$ php-fpm7.4 -v

Step 4 — Configuring Nginx to Use the PHP Processor

Create Server Block Files for Each Domain, your root domain and images where the SWF is located. Change example.com for your domain where Cosmic running.

$ sudo nano /etc/nginx/sites-available/example.com

Open the new file you created in your text editor with sudo privileges and paste the code below.

server {
	listen 80;
	listen [::]:80;

	root /var/www/example.com/Cosmic/public;
	index index.php index.html index.htm;

	server_name example.com www.example.com;

	location / {
		try_files $uri $uri/ /index.php?$query_string;
	}

	location ~ \.php$ {
		include snippets/fastcgi-php.conf;
		fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
	}
} 

Next, we need to modify the server_name to match requests for our first domain. We can additionally add any aliases that we want to match. We will add a www.example.com alias to demonstrate.

Create the Second Server Block File

$ sudo nano /etc/nginx/sites-available/images.example.com

Open the new file you created in your text editor with sudo privileges and paste the code below.

server {
	listen 80;
	listen [::]:80;

	root /var/www/images.example.com;
	index index.html index.htm;

	server_name images.example.com www.images.example.com;

	location / {
		try_files $uri $uri/ /index.php?$query_string;
	}
}

Step Four: Enable your Server Blocks and Restart Nginx

Now that we have our server block files, we need to enable them. We can do this by creating symbolic links from these files to the sites-enabled directory, which Nginx reads from during startup.

We can create these links by typing:

$ sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
$ sudo ln -s /etc/nginx/sites-available/images.example.com /etc/nginx/sites-enabled/

restart Nginx to enable your changes:

$ sudo systemctl reload nginx

Step 5 — Install Cosmic

$ sudo mkdir /var/www/example.com
$ cd /var/www/example.com

$ sudo apt install git
$ sudo git clone https://github.com/devraizer/Cosmic.git ./

$ cd /var/www/example.com/Cosmic
    $ sudo apt install curl
$ curl -s https://getcomposer.org/installer | php

$ php composer.phar update

$ sudo chmod -R 777 App
$ sudo chmod -R 777 public
$ sudo chmod -R 777 Core

Step 6 — Configure Arcturus Morningstar

$ mkdir /home/Arcturus
$ cd /home/Arcturus
$ wget https://git.krews.org/morningstar/Arcturus-Community/uploads/79714cdd8e8a45d3d8eab3d79608d8bf/2-3-0.zip

$ sudo apt-get install unzip
$ unzip 2-3-0.zip

Import Morningstar database to mariadb-mysql Fill in your username and password you already setup in Step 2 — Installing MariaDB.

$ mysql -u username -p database < /home/Arcturus/morningstar-base-2-3.0.sql
	> enter password

Wait untill its done...

Edit config.ini and change default database settings to your database settings.

$ sudo nano config.ini

Linux is built that when you close your SSH your session will be lost and everything will close That means that if your emulator is running it will be closed when you close your session. For that we have a program called screen that everything runs in the background.

$ sudo apt install screen
$ sudo apt install default-jre

$ sudo screen

Press space 2 times.

$ java -jar Habbo-2.2.2-jar-with-dependencies.jar

Emulator is now running, to run it in the background press ctrl - a + b.
Step 7 — Install Morningstar Catalogue

$ sudo mkdir /var/www/images.example.com
$ sudo cd /var/www/images.example.com
$ sudo wget https://git.krews.org/morningstar/morningstar-catalogue/-/archive/master/morningstar-catalogue-master.zip

$ unzip morningstar-catalogue-master.zip

$ mysql -u username -p database < /var/www/images.example.com/morningstar-catalogue-master/SQL/catalog_clothing.sql
	> enter password
$ mysql -u username -p database < /var/www/images.example.com/morningstar-catalogue-master/SQL/catalog_club_offers.sql
	> enter password
$ mysql -u username -p database < /var/www/images.example.com/morningstar-catalogue-master/SQL/catalog_featured_pages.sql
	> enter password
$ mysql -u username -p database < /var/www/images.example.com/morningstar-catalogue-master/SQL/catalog_items.sql
	> enter password	
$ mysql -u username -p database < /var/www/images.example.com/morningstar-catalogue-master/SQL/catalog_pages.sql
	> enter password
$ mysql -u username -p database < /var/www/images.example.com/morningstar-catalogue-master/SQL/gift_wrappers.sql
	> enter password
$ mysql -u username -p database < /var/www/images.example.com/morningstar-catalogue-master/SQL/items_base.sql
	> enter password

$ mv /var/www/images.example.com/morningstar-catalogue-master/SWF/ms-swf /var/www/images.example.com/library

$ cd /var/www/images.example.com/library/gamedata

$ sed -i -- 's/localhost/images.example.com/g' external_variables.txt
$ sed -i -- 's/ms-swf/library/g' external_variables.txt

$ cd override
	
$ sed -i -- 's/localhost/images.example.com/g' external_override_variables.txt
$ sed -i -- 's/ms-swf/library/g' external_override_variables.txt

Step 8 — Configure Cosmic

$ Import Cosmic database in which is located in Database folder in Cosmic git

$ Enter database settings in .env file which is located in root folder of Cosmic folder (fixes db fails)

Step 9 - Remember to check config.php file in folder App in /var/www/example.com/Cosmic/
$ go into - nano confing.php -  'client_swf'                  => 'HabboNew.swf', change to 'Habbo.swf', 
$ Change also 'client_host'                 => 'ip from this file',  'client_host'                 => 'to your VPS ip or hamachi',
$ Change also  'domain'      => 'example.com', to your 'domain',
      'cpath'       => 'https://images.example.com/library',
$ 'shortname'   => 'Habbo', to your 'Hotel name',
      'sitename'    => 'Habbo' to your 'Hotel name',