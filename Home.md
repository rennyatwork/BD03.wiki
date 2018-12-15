# Installation ElasticSearch 6.5 sur Ubuntu 18.04

Dans ce tutoriel on va démontrer l'installation des produits Elastic Search (Elastic Search, Kibana, Filebeat, Logstash)

## Pré-requis
* VirtualBox installé 5.2.20
* Machine Ubuntu 18.04 installé sur VirtualBox
* Environement graphique installé sur Ubuntu (par exemple, Mate)
* Accès au compte root ou être membre de sudoers
* Machine Linux avec assès à l'Internet

1. Se logger sur la machine virtuelle Ubuntu et installer Java 1.8, si ce n'est déjà fait.
La version utilisée est [https://download.oracle.com/otn-pub/java/jdk/8u191-b12/2787e4a523244c269598db4e85c51e0c/jdk-8u191-linux-x64.tar.gz](https://download.oracle.com/otn-pub/java/jdk/8u191-b12/2787e4a523244c269598db4e85c51e0c/jdk-8u191-linux-x64.tar.gz)

2. Ajuster les configurations de réseau
* /etc/hosts. Attention au FQDN
* /etc/hostname

## Obtention et installation d'elastic search

- Importer la clé pourle gestionnaire de packages
`$ wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -`

- Ajouter Elastic à la liste de répositoires
`echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list`

- Mettre à jour la liste du gestionnaire de packages APT
`sudo apt update`

Ensuite, éditer le fichier /etc/elasticsearch/elsaticsearch.yml et décommenter la ligne qui comment par network.host

---> colocar aqui img elasticsearch.yml <----

Sauvegarder et quitter

### Initialiser, activer et tester elasticsearh.

Pour initiliaser:
`sudo systemctl start elasticsearch`

Activer elasticsearch:
`sudo systemctl enable elasticsearch`

Tester elasticsearch:
`curl -X GET "localhost:9200"`

La sortie semble à cela:

---> 15-sortieElasticSearch <---

## Installation et configuration Kibana
L'installation de Kibana sous Ubuntu est simple:

`sudo apt install kibana`

Ensuite, activer et initialiser le service:

`sudo systemctl enable kibana`

`sudo systemctl start kibana`

Si tout se passe bien, vous pouvez ouvrir le navigateur et aller à l'adresse suivante:

[http://localhost:5601](http://localhost:5601)

Si c'est la première fois que vous utilisez kibana, vous verrez quelque chose comme cela:

-----> ajouter ici image welcome to Kibana <----------



## [Étape facultative] Configuration nginx
Kibana est configuré pour écouter seulement sur localhost. Pour permettre un accès externe, il faut configurer nginx. Pour notre besoin, cette étape et facultative.

Pour configurer nginx:
`echo "kibanaadmin:`openssl passwd -apr1`" | sudo tee -a /etc/nginx/htpasswd.users`

Donner un mot de passe à l'utilisateur kibanaadmin (et mémoriser-le!)

Ensuite, crér un fichier de bloc nginx (remplacer \<FQDN\> avec votre FQDN):

`sudo nano /etc/nginx/sites-available/<FQDN>`

La prochaine étape est la configuration le fichier /etc/nginx/sites-available/\<FQDN\> que vous venez de créer:

`server {
    listen 80;

    server_name \<FQDN\>;

    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/htpasswd.users;

    location / {
        proxy_pass http://localhost:5601;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}`

Après ça, il faut crér un lien symbolique vers le répertoire sites-enabled:

`sudo ln -s /etc/nginx/sites-available/\<FQDN\>/etc/nginx/sites-enabled/\<FQDN\>`

Pour vérifier si la syntaxe est correcte:

`sudo nginx -t`

La sortie doit être "syntax is ok"

Si tout se passe bien, on continue avec les commandes:

`sudo nginx -t`

et

`sudo ufw allow 'Nginx Full'`

Kibana doit être accessible via son FQDN ou adresse IP.
Ouvrer un navigateur et essayer:

`http://your_server_ip/status`

Si c'est la première fois que vous utilisez kibana, vous verrez quelque chose comme cela:

-----> ajouter ici image welcome to Kibana <----------

## Installation et configuration de Logstash

