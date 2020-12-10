Welcome to the times_up wiki!

# This is made for understand how you can install this project on a virtual machine

For make it alive you have to install laravel, if you don't know how don't worry i will explain to you how you can do it.

## You have to follow the following instruction:
- first you have do have vagrant and virtualbox install on your computer
- then do a vagrant init and make sure your vagrant file look like this one:
    ``` 
    # -*- mode: ruby -*-
    # vi: set ft=ruby :
    Vagrant.configure("2") do |config|
    config.vm.box = "ubuntu/xenial64"
    config.vm.network "private_network", ip: "192.168.33.10"
    config.vm.synced_folder "./data", "/var/www/html"

    config.vm.provider "virtualbox" do |vb|
        vb.memory = "2048"
    end
    end 
    ```
- then vagrant up and you have to do some commande:
    
    - sudo apt update
    - sudo add-apt-repository ppa:ondrej/php
    - sudo apt update
    - sudo apt install php7.4 apache2 libapache2-mod-php7.4 mysql-server php7.4-mysql php7.4-mbstring php7.4-dom zip
    - udo service apache2 restart
- then you have to install composer and move it:
    - first you have to be in /var/www/html then go on <a href="https://getcomposer.org/download/" target="_blank">composer</a> website and do the 4th lines, after that move it with "sudo mv composer.phar /usr/local/bin/composer"
- then go in /etc/apache2/envvars for modify your user name:
    - export APACHE_RUN_USER=’user name’(in vagrant it's vagrant)
    - export APACHE_RUN_GROUP=’user name’(in vagrant it's vagrant)
- then go in /etc/apache2/sites-available/000-default.conf and to do:
    - modification on the line DocumentRoot /var/www/html/”name of the folder where you're going to install laravel”/laravel/public
    - add the following line before the last braquette ‘</VirtualHost>’:
        ```
        <Directory /var/www/html>
            Options Indexes FollowSymLinks MultiViews
            AllowOverride All
            Require all granted
        </Directory>
        ```
    - exit and do : sudo a2enmod rewrite
    - and : sudo service apache2 restart
- then you juste have to go on the folder where you want to have laravel and clone this repositorie
- last thing is to do composer install

## You're almost at the end

You have know to open your google and search for the ip you decided in your vagrant file

    config.vm.network "private_network", ip: "192.168.33.10"

then you have to :
- rename your fille ".env.exemple" by ".env" 
- after that done you have to refresh the page and to click on the button of the error laravel (his name is generat key), refresh the page

after that you have to creat the database times_up and in your .env you have to change the ligne : 

    DB_DATABASE=vagrant 
by

    DB_DATABASE=times_up

last thing you have to do a migate by clicking on the button on the web page after refreshing it

If you have any problem go on the librarie of laravel

<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400"></a></p>
