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

3. Ensuite, obtention et installation d'elastic search

- Importer la clé pourle gestionnaire de packages
`$ wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -`

- Ajouter Elastic à la liste de répositoires
`echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list`

- Mettre à jour la liste du gestionnaire de packages APT
`sudo apt update`

Ensuite, éditer le fichier /etc/elasticsearch/elsaticsearch.yml et décommenter la ligne qui comment par network.host
<<colocar aqui img elasticsearch.yml>>

Sauvegarder et quitter

4. Initialiser, activer et tester elasticsearh.

Pour initiliaser:
`sudo systemctl start elasticsearch`

Activer elasticsearch:
`sudo systemctl enable elasticsearch`

Tester elasticsearch:
`curl -X GET "localhost:9200"`

La sortie semble à cela:
`{
  "name" : "METPSWe",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "xFk6UxbKQ9i8FOKwxyyKYw",
  "version" : {
    "number" : "6.5.2",
    "build_flavor" : "default",
    "build_type" : "deb",
    "build_hash" : "9434bed",
    "build_date" : "2018-11-29T23:58:20.891072Z",
    "build_snapshot" : false,
    "lucene_version" : "7.5.0",
    "minimum_wire_compatibility_version" : "5.6.0",
    "minimum_index_compatibility_version" : "5.0.0"
  },
  "tagline" : "You Know, for Search"
}
`

