# SOC Platform

Projet de fin d’année à l’ENSA Khouribga. La plateforme de laboratoire combine la supervision des hôtes, l’analyse des journaux de sécurité et l’administration distante.

## Architecture

- Zabbix supervise la disponibilité et les métriques des hôtes.
- Filebeat et Winlogbeat transmettent les journaux Linux et Windows à Elasticsearch. Kibana permet de les explorer et d’évaluer les règles.
- Apache Guacamole fournit les accès SSH et RDP depuis le navigateur. Nginx fournit l’accès HTTPS et Guacamole applique l’authentification TOTP.
- Linux Audit produit les traces des opérations sur les fichiers surveillés.

## Détection

Les filtres du dossier [`rules/`](rules/) sont des requêtes Elasticsearch Query DSL. Les seuils, les fenêtres et la planification se configurent dans les règles Kibana.

| Scénario | Index | Seuil sur 5 minutes | Évaluation | Vérification effectuée |
|---|---|---|---|---|
| [Échecs Windows non locaux](rules/windows-logon-failures.json) | `winlogbeat-*` | 3 événements | Toutes les 5 minutes | Déclenchement et trace indexée |
| [Échecs SSH répétés](rules/echecs-ssh.json) | `filebeat-*` | 3 événements | Toutes les 5 minutes | Déclenchement et trace indexée |
| [Échecs SSH par adresse source](rules/ssh-brute-force.json) | `filebeat-*` | 5 événements par adresse | Chaque minute | Configuration et exécution |
| [Connexion RDP réussie](rules/windows-rdp.json) | `winlogbeat-*` | 1 événement | Chaque minute | Configuration et exécution |
| [Installation d’un service Windows](rules/windows-service.json) | `winlogbeat-*` | 1 événement | Chaque minute | Configuration et exécution |

Pour les deux scénarios validés de bout en bout, Kibana a enregistré une trace de l’alerte dans l’index Elasticsearch `soc-detections`.

## Déploiement

Le dépôt contient les fichiers Compose de [Zabbix](zabbix/docker-compose.yml), d’[Elasticsearch et Kibana](elk/docker-compose.yml) et de [Guacamole](guacamole/docker-compose.yml), ainsi que les filtres de détection. Les fichiers Compose ont été adaptés à partir des configurations du laboratoire.

1. Dans le dossier du service à déployer, copie `.env.example` vers `.env` et renseigne tes propres valeurs. Les ports de Zabbix, d’Elasticsearch et de Kibana écoutent par défaut sur l’interface locale. Si des agents se connectent depuis d’autres machines, configure `SOC_BIND_ADDRESS` avec l’adresse de l’interface du réseau de laboratoire.
2. Pour Elastic, place tes certificats et clés TLS dans `elk/certs/`, selon les chemins indiqués dans le fichier Compose. Sur une installation neuve, configure le mot de passe du compte `kibana_system` dans Elasticsearch, puis reporte-le dans `elk/.env`. [Documentation Elastic](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/reset-password.html)
3. Sur une installation Guacamole neuve, initialise le schéma MariaDB avant le premier accès. Le service web écoute sur `127.0.0.1:8090` pour être relayé par Nginx. [Documentation Apache Guacamole](https://guacamole.apache.org/doc/1.6.0/gug/guacamole-docker.html)
4. Dans chaque dossier, valide la configuration avec `docker compose config --quiet`, puis démarre les services avec `docker compose up -d` une fois les prérequis réunis. [Documentation Docker Compose](https://docs.docker.com/reference/cli/docker/compose/config/)

Les configurations Nginx, Filebeat et Winlogbeat sont à renseigner sur les machines du laboratoire. La base existante, les certificats, les journaux et les fichiers `.env` de la VM sont propres au déploiement.
