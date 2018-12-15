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



## Configuration nginx
Kibana est configuré pour écouter seulement sur localhost. Pour permettre un accès externe, il faut configurer nginx. 

### Installer et configurer nginx:

`sudo apt install nginx`


Pour configurer nginx:

**echo "kibanaadmin:`openssl passwd -apr1`" | sudo tee -a /etc/nginx/htpasswd.users**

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
Logstash permet l'obtention des données des différentes sources et leurs conversion dans un format commun.

Pour installer logstash:

`sudo apt install logstash`

Logstash fonctionne comme un pipeline dont les éléments requis sont "input" et "output". Les "filters" sont facultatives.

-----> p25-pipelineLogstash <-------

On va crér un example avec input, filters et output.

### Input
Crér un fichier de configuration /etc/logstash/conf.d/02-beats-input.conf et éditer-le comme suit:

`input {
  beats {
    port => 5044
  }
}`

### Filters
Créer un fichier de filtre /etc/logstash/conf.d/10-syslog-filter.conf.
Éditer-le comme suit (exemple de la [documentation officielle d'Elasticsearch](https://www.elastic.co/guide/en/logstash/6.x/logstash-config-for-filebeat-modules.html#parsing-system)

`filter {
  if [fileset][module] == "system" {
    if [fileset][name] == "auth" {
      grok {
        match => { "message" => ["%{SYSLOGTIMESTAMP:[system][auth][timestamp]} %{SYSLOGHOST:[system][auth][hostname]} sshd(?:\[%{POSINT:[system][auth][pid]}\])?: %{DATA:[system][auth][ssh][event]} %{DATA:[system][auth][ssh][method]} for (invalid user )?%{DATA:[system][auth][user]} from %{IPORHOST:[system][auth][ssh][ip]} port %{NUMBER:[system][auth][ssh][port]} ssh2(: %{GREEDYDATA:[system][auth][ssh][signature]})?",
                  "%{SYSLOGTIMESTAMP:[system][auth][timestamp]} %{SYSLOGHOST:[system][auth][hostname]} sshd(?:\[%{POSINT:[system][auth][pid]}\])?: %{DATA:[system][auth][ssh][event]} user %{DATA:[system][auth][user]} from %{IPORHOST:[system][auth][ssh][ip]}",
                  "%{SYSLOGTIMESTAMP:[system][auth][timestamp]} %{SYSLOGHOST:[system][auth][hostname]} sshd(?:\[%{POSINT:[system][auth][pid]}\])?: Did not receive identification string from %{IPORHOST:[system][auth][ssh][dropped_ip]}",
                  "%{SYSLOGTIMESTAMP:[system][auth][timestamp]} %{SYSLOGHOST:[system][auth][hostname]} sudo(?:\[%{POSINT:[system][auth][pid]}\])?: \s*%{DATA:[system][auth][user]} :( %{DATA:[system][auth][sudo][error]} ;)? TTY=%{DATA:[system][auth][sudo][tty]} ; PWD=%{DATA:[system][auth][sudo][pwd]} ; USER=%{DATA:[system][auth][sudo][user]} ; COMMAND=%{GREEDYDATA:[system][auth][sudo][command]}",
                  "%{SYSLOGTIMESTAMP:[system][auth][timestamp]} %{SYSLOGHOST:[system][auth][hostname]} groupadd(?:\[%{POSINT:[system][auth][pid]}\])?: new group: name=%{DATA:system.auth.groupadd.name}, GID=%{NUMBER:system.auth.groupadd.gid}",
                  "%{SYSLOGTIMESTAMP:[system][auth][timestamp]} %{SYSLOGHOST:[system][auth][hostname]} useradd(?:\[%{POSINT:[system][auth][pid]}\])?: new user: name=%{DATA:[system][auth][user][add][name]}, UID=%{NUMBER:[system][auth][user][add][uid]}, GID=%{NUMBER:[system][auth][user][add][gid]}, home=%{DATA:[system][auth][user][add][home]}, shell=%{DATA:[system][auth][user][add][shell]}$",
                  "%{SYSLOGTIMESTAMP:[system][auth][timestamp]} %{SYSLOGHOST:[system][auth][hostname]} %{DATA:[system][auth][program]}(?:\[%{POSINT:[system][auth][pid]}\])?: %{GREEDYMULTILINE:[system][auth][message]}"] }
        pattern_definitions => {
          "GREEDYMULTILINE"=> "(.|\n)*"
        }
        remove_field => "message"
      }
      date {
        match => [ "[system][auth][timestamp]", "MMM  d HH:mm:ss", "MMM dd HH:mm:ss" ]
      }
      geoip {
        source => "[system][auth][ssh][ip]"
        target => "[system][auth][ssh][geoip]"
      }
    }
    else if [fileset][name] == "syslog" {
      grok {
        match => { "message" => ["%{SYSLOGTIMESTAMP:[system][syslog][timestamp]} %{SYSLOGHOST:[system][syslog][hostname]} %{DATA:[system][syslog][program]}(?:\[%{POSINT:[system][syslog][pid]}\])?: %{GREEDYMULTILINE:[system][syslog][message]}"] }
        pattern_definitions => { "GREEDYMULTILINE" => "(.|\n)*" }
        remove_field => "message"
      }
      date {
        match => [ "[system][syslog][timestamp]", "MMM  d HH:mm:ss", "MMM dd HH:mm:ss" ]
      }
    }
  }
}
`
### Output
Crér le fichier d'output /etc/logstash/conf.d/30-elasticsearch-output.conf.
Éditer-le comme suit:

`output {
  elasticsearch {
    hosts => ["localhost:9200"]
    manage_template => false
    index => "%{[@metadata][beat]}-%{[@metadata][version]}-%{+YYYY.MM.dd}"
  }
}`

### Tester et initialiser le service
Pour tester la configuration (ça peut prendre un peu de temps pour la commande finaliser):
`sudo -u logstash /usr/share/logstash/bin/logstash --path.settings /etc/logstash -t`

Le résultat attendu est "Configuration OK"

Si tout va bien, continuer avec les commandes:

`sudo systemctl start logstash`

`sudo systemctl enable logstash`

## Installation et configuration de Filebeat

Filebeat set à collecter des fichiers des logs et les envoyer à Logstash ou Elasticsearch.

L'installation sous Ubuntu est simple:

`sudo apt install filebeat`

Ensuite, on configure Filebeat pour qu'il se connecte à Logstash. Pour ce faire, éditer le fichier **/etc/filebeat/filebeat.yml** . Ce que l'on va faire c'est commenter la ligne output.elasticsearch. Elle doit se sembler à la figure en bas:

---------->   30-filebeatConfig.png <----------

Toujours dans le même fichier, configure la section output.logstash. Enlever le \"#\" devat les lignes output.logstash et hosts:

----------> 35-filebeat-Logstash.png <------------------

Sauvegarder le fichier et quitter.

Ensuite, activer filebeat:

`sudo filebeat modules enable system`

Et voir la liste de modules:

`sudo filebeat modules list`

La sortie des deux commandes semble à cela:

--------> 40-filebeatListOutput  <------------

La prochaine étape est de charger le template d'index d'Elasticsearch:

`sudo filebeat setup --template -E output.logstash.enabled=false -E 'output.elasticsearch.hosts=["localhost:9200"]'`

Filebeat vient avec des exemples de dashboard Kibana qui vous permettent de visualiser des données de Filebeat dans Kibana. Pourtant, avant d'utiliser le dashboard il faut créer un patron d'index et charger les dashboards dans Kibana.

Lorsque l'on charges les dashboards, Filebeat se connecte à Elasticsearch pour vérifiver la version de l'information. Pour charger les dashboards quand Lostash est activé, il faut désactiver l'output de Logstash et activer l'output d'Elasticsearch (la commande peut prendre un peu de temps pour finir d'exécuter):

`sudo filebeat setup -e -E output.logstash.enabled=false -E output.elasticsearch.hosts=['localhost:9200'] -E setup.kibana.host=localhost:5601`

### Initialiser et activer filebeat

`sudo systemctl start filebeat`

`sudo systemctl enable filebeat`

Pour vérifier qu'Elasticsearch rećoit des données, exécuter la commande suivante:
`curl -XGET 'http://localhost:9200/filebeat-*/_search?pretty'`

La sortie doit être quelque chose comme:

-------->  45-filebeat-curl <-----------

L'important est que ça sorte quelque chose différente de 0.

Une sortie comme celle-ci est mauvaise:

---------> 46 filebeat bad result  <-------------

