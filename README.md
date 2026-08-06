# Accès Internet via un Fournisseur de Services Internet (FSI)

Simulation Cisco Packet Tracer illustrant comment un client accède à Internet
via une connexion **DSL**, en passant par un routeur de FSI, jusqu'à un
serveur **DNS** et un serveur **Web** publics.

## Topologie

![Topologie du réseau](topology.png)

`PC client → DSL Modem0 → Router0 (FSI) → Internet (Cloud0) → DNS / www.siteweb.com`

## Plan d'adressage

| Device | IP |
|---|---|
| PC FSI | 89.89.255.1 /24 |
| DNS | 89.89.255.2 /24 |
| www.siteweb.com | 89.89.255.3 /24 |
| Router0 | 89.89.255.254 /24, 89.89.15.254 /20 |

## Ce que démontre ce projet

- Chaîne complète d'accès Internet : client → modem DSL → routeur FSI → cloud Internet
- Résolution de nom de domaine via un serveur **DNS** dédié
- Hébergement d'un site web (`www.siteweb.com`) accessible publiquement
- Bon exemple pédagogique pour expliquer "comment fonctionne Internet" pas à pas

## Fichiers

- `projet-11-acces-internet-fai.pkt` — fichier Packet Tracer original (ouvrir avec Cisco Packet Tracer)
- `topology.png` — schéma de la topologie
