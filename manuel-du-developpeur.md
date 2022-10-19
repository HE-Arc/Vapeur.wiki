### Éléments nécessaires pour développer le projet 
Le site utilise dbal pour altérer les tables existantes.

Pour l'installer, exécuter la commande `composer require doctrine/dbal`

### Pour déployer le site
- `ssh laravel@157.26.64.211 -p31775`
- créer clé ssh `ssh-keygen` (à la racine, au ~)
- `sudo chown laravel:www-data -R /home/laravel/project/`
- `git clone git@github.com:HE-Arc/Vapeur.git`