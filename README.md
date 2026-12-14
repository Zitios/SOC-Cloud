# SOC Cloud : Wazuh et Suricata sur Oracle Cloud

Projet personnel réalisé en avril 2025, pendant mon apprentissage en cybersécurité.

## Le projet

Je voulais monter mon propre petit SOC pour comprendre concrètement comment fonctionne la détection : collecter des logs, écrire des règles, lancer des attaques simples et vérifier que les alertes remontent.

J'ai utilisé deux VM Ubuntu sur Oracle Cloud (offre d'essai) :
- une **VM SIEM** avec Wazuh All-in-One, puis Suricata ;
- une **VM victime** avec l'agent Wazuh.

Les attaques de test venaient de la VM victime et d'une VM Kali en local.

## Ce que contient la V1

- Installation de Wazuh et ouverture des ports (Security Lists Oracle + iptables)
- Connexion de l'agent Wazuh de la VM victime au manager
- Deux règles Wazuh personnalisées : détection de l'utilisation de nmap et des connexions SSH avec un utilisateur inexistant
- Installation de Suricata, règle personnalisée de détection de scan SYN et remontée des alertes dans Wazuh

Pendant les tests, la règle SSH a aussi détecté de vraies tentatives de connexion venant d'Internet, ce que je n'avais pas prévu.

## Ce que je veux améliorer (V2)

- La règle Suricata est trop bruyante (une alerte par paquet SYN) : je veux ajouter un seuil
- Restreindre les ports exposés à mon IP au lieu de tout Internet
- Corriger une erreur iptables de la V1 (suppression de la règle loopback)
- Automatiser le déploiement avec des scripts
