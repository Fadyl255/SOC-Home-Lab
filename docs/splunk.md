# Splunk Enterprise

## Installation

Splunk Enterprise est installé sur Ubuntu Server à l’emplacement `/opt/splunk`.

Adresse Web :

```text
http://192.168.99.20:8000
```

Port de réception :

```text
9997/TCP
```

Le démarrage automatique de Splunk est activé.

## Universal Forwarders

Les Forwarders sont configurés pour envoyer les données vers :

```text
192.168.99.20:9997
```

Sur Windows, les entrées collectées sont définies dans `inputs.conf` pour les journaux Application, Security et System. Kali transmet ses événements SSH Linux.

## Vérification générale

```spl
index=main
| stats count by host, sourcetype
```

