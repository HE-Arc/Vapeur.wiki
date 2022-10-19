### Éléments nécessaires pour développer le projet 
Le site utilise dbal pour altérer les tables existantes.

Pour l'installer, exécuter la commande `composer require doctrine/dbal`

### Pour déployer le site
- `ssh laravel@157.26.64.211 -p31775`
- créer clé ssh `ssh-keygen` (à la racine, au ~) *une meilleur pratique aurait été d'utilisé un token et pas une clé*
- `sudo chown laravel:www-data -R /home/laravel/project/vapeur`
- `sudo chmod -R 770 /home/laravel/project/vapeur`
- `sudo chmod -R 775 /home/laravel/project/vapeur/public`
- `git clone git@github.com:HE-Arc/Vapeur.git`
- aller sous `/etc/nginx/sites-enabled/default` et modifier la variable root avec `/home/laravel/project/vapeur/public`

#### Connexion à la base de données (voir <a href="https://github.com/HE-Arc/slides-devweb/wiki/Comment-utiliser-les-containers-laravel#connexion-%C3%A0-la-base-de-donn%C3%A9es" target="_blank">doc</a>)
- `sudo su`
- `cd /root/config-mount`
- `cat mysql-database` (faire pareil pour les autres, pour savoir ce qu'il y a dedans et mettre ça dans .env qui est sous `project/vapeur`, faire `ls -las` pour l'afficher vu que c'est un fichier qui commence par `.`)
- `cd /root/secret-mount`
- `cat secret-mount` (mettre ça dans .env)

- `composer install`
- `php artisan migrate`
- `php artisan key:generate`

#### Pour push les changement en production
- `git pull`
- `composer install`
- `php artisan migrate`
- `php artisan db:seed`