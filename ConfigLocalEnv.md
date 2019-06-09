## Variables d'environnements

### Nginx
Dans un fichier séparé ou dans la partie du fichier serveur /etc/nginx/sites-enabled/<votre-conf>

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php5-fpm.sock;
    }

Pour déclarer les variables, ajouter les lignes entre include et fastcgi_pass

    fastcgi_param DTNHTFFF_USER <value>;
    fastcgi_param DTNHTFFF_PWD  <value>;
    fastcgi_param DTNHTFFF_HOST <value>;
    fastcgi_param DTNHTFFF_PORT <value>;
    fastcgi_param DTNHTFFF_DATABASE <value>;
    fastcgi_param DTNHTFFF_EMAIL <value>;
    fastcgi_param DTNHTFFF_PROTOCOL <https|http>;

### Apache
Dans la partie <VirtualHost></VirtualHost> de votre serveur, il faut ajouter

    SetEnv DTNHTFFF_USER <value>
    SetEnv DTNHTFFF_PWD  <value>
    SetEnv DTNHTFFF_HOST <value>
    SetEnv DTNHTFFF_PORT <value>
    SetEnv DTNHTFFF_DATABASE <value>
    SetEnv DTNHTFFF_EMAIL <value>
    SetEnv DTNHTFFF_PROTOCOL <https|http>

### Définition
+ DTNHTFFF_USER: Utilisateur de la base de données DTNHTFFF_DATABASE (htfff)
+ DTNHTFFF_DATABASE: Base de données de la DTN (dtn_htfff)
+ DTNHTFFF_PWD: mot de passe de l'utilisateur de la base de données
+ DTNHTFFF_HOST: adresse IP d'écoute du serveur mysql
+ DTNHTFFF_PORT: port d'écoute du serveur mysql
+ DTNHTFFF_PROTOCOL: protocol des inclusions des pages PHP (http ou https)
+ DTNHTFFF_EMAIL: adresse email pour l'envoie des iihelp

## Configuration base de données locale

TODO

