## Install MyJob on a development machine

In this guide we:

* Install the Laravel Homestead virtual machine
* Configure Homestead to map the right local folders
* Pull the code of MyJob2 and make it work!


***


Create folder where the general Homestead box (used for all laravel projects together) will be placed.
Here we use ~/AGEPoly/vagrant as Homestead folder & ~/AGEPoly/projects as MyJob2 folder, choose whichever folder architecture you feel comfortable with.

`mkdir ~/AGEPoly/vagrant/`

Git clone Homestead to this folder

`cd ~/AGEPoly/vagrant/`

`git clone https://github.com/laravel/homestead.git Homestead`


Create folder where myjob2 will live

`mkdir ~/AGEPoly/projects`

Git clone myjob to the projects folder

`cd ~/AGEPoly/projects`

`git clone git@github.com:zifeo/Myjob.git myjob2`

Download the homestead vagrant box

`vagrant box add laravel/homestead`

Create your yaml file to specify the Homestead box parameters

`cd ~/AGEPoly/vagrant/Homestead`

`bash init.sh`

`vim ~/.homestead/Homestead.yaml`

Edit the Homestead.yaml to map your local folders to the folders in the vagrant vm. You should get something like:

```
folders:
 - map: ~/AGEPoly/projects
 to: /home/vagrant/Code/projects

sites:
 - map: my.job
 to: /home/vagrant/Code/projects/myjob2/public
 - map: adminer
 to: /home/vagrant/Code/projects/adminer
```
(we also installed adminer for light database management, but it's optional)

Here myjob and adminer will be available in your favorite browser by typing `http://my.job` and `http://adminer`

Edit your hosts to accepts my.job/ and adminer/
```bash
sudo echo “192.168.10.10 my.job” >> /etc/hosts
sudo echo “192.168.10.10 adminer” >> /etc/hosts
```

Start the Homestead box & log in
```bash
vagrant up
vagrant ssh
```

Run composer to do *stuff*
```bash
cd /home/vagrant/Code/projects/myjob2/
composer install
```

(if you didn't install composer globally, you can alternatively install composer locally in the project folder:
```bash
curl -sS https://getcomposer.org/installer | php -- --install-dir=/home/vagrant/Code/projects/myjob2
php composer.phar install
```
)

Create random encryption key 
```bash
random_key=`date +%s | sha256sum | base64 | head -c 32` 
echo "<?php return array( 'encryption_key' => '$random_key' ); ?> " > /home/myjob/laravel/.env.local.php
```

Create the structure & content of the database
```bash
php artisan migrate
php artisan migrate —seed
```