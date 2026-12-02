# Architecture réseau

## Réseau

- Réseau : VMware VMnet8
- Sous-réseau : `192.168.99.0/24`
- Passerelle : `192.168.99.2`
- DHCP VMware : `192.168.99.128` à `192.168.99.254`

Les adresses statiques ont été choisies hors de la plage DHCP.

## Flux principaux

```text
Windows 10  ─┐
DC01        ─┼─ Universal Forwarder ──> Ubuntu/Splunk:9997
Kali Linux  ─┘
```

Accès analyste : `http://192.168.99.20:8000`.

## Points de contrôle

- DC01 atteint la passerelle.
- Ubuntu atteint DC01.
- Kali VMware a été replacée sur le réseau `192.168.99.0/24`.
- Les Forwarders sont connectés au port Splunk `9997`.
