# Détections et recherches SPL

## Échecs de connexion Windows

```spl
index=main sourcetype=WinEventLog:Security EventCode=4625
| stats count by host, Account_Name, Source_Network_Address
```

## Comptes verrouillés

```spl
index=main sourcetype=WinEventLog:Security EventCode=4740
| stats count by host, Account_Name, Caller_Computer_Name
```

## Changements de groupes AD

```spl
index=main sourcetype=WinEventLog:Security
(EventCode=4728 OR EventCode=4729 OR EventCode=4732 OR EventCode=4733)
| stats count by host, EventCode, Account_Name, Group_Name
```

## Connexions privilégiées

```spl
index=main sourcetype=WinEventLog:Security EventCode=4672
| stats count by host, Account_Name, Logon_ID
```

## Échecs SSH Kali

```spl
index=main host=kali ("Failed password" OR "Failed publickey" OR "authentication failure")
| stats count by host, source
```

## Événements par hôte

```spl
index=main
| stats count by host
| sort - count
```

