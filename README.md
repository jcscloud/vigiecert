# VigieCert

**English** · [Français](#-version-française)

A small app that checks whether a website is ready for **15 March 2027**, the day Chrome stops trusting certificate authorities that use a P-256 key, and whether it already accepts post-quantum connections.

> The source code is private for now. This repository presents the project, how it works and what it found.

![VigieCert home screen](captures/1-accueil.png)

## Why

In December 2026, the NSA asked operators of critical systems to speed up their move to post-quantum cryptography. The affected algorithm has not been officially named, but P-256 is widely suspected. Small businesses have no simple way to know if their website is concerned. VigieCert answers in plain French: green, orange or red.

## How it works

```mermaid
flowchart LR
    A[Website address] --> B[Normal HTTPS connection]
    B --> C[Read the certificate<br/>and its authorities]
    A --> D[TLS 1.3 hello offering only<br/>X25519MLKEM768]
    C --> E{Result}
    D --> E
    E --> F[Green, orange or red<br/>+ explanation]
```

1. **Certificate chain**: is one of the authorities using a P-256 key? Is the certificate valid, and when does it expire?
2. **Post-quantum**: the app sends a hand-built TLS 1.3 ClientHello that offers only `X25519MLKEM768`, then reads the server's answer.
3. If something cannot be checked, it says "not verified", never "OK".

It makes two ordinary connections per website and only reads what the server sends to any visitor. It is not a penetration test.

## First real test: 10 local businesses

31 December 2026, websites of businesses around Bellegarde-sur-Valserine (France). Names are not published.

| Check | Result |
|---|---|
| Authority using P-256 | **0 of 10** |
| Accept post-quantum connections | **7 of 10** |
| Valid certificate | **10 of 10** |

None of them is concerned by the March deadline. Ten websites is a very small sample: it says nothing about websites in general.

![Anonymous results](captures/2-resultats-anonymes.png)

## Tests and a bug

- 5 test servers (P-256 authority, no post-quantum, TLS 1.2 only, all good, offline): all classified correctly.
- **Bug found during the real test:** a website turned orange only because its certificate expired in 14 days, although automatic renewal often happens later. The limit is now 7 days.

## Limits

- Green does not mean a website is secure. Red does not mean it was hacked.
- It runs on a Windows PC, not online yet.

## Tech

Node.js (`tls`, `net`, no external dependency) · HTML/CSS/JavaScript · TLS 1.3 · X.509. Built with the help of an AI assistant (Claude).

**Contact:** contact.webpulselocal@gmail.com · [LinkedIn](https://www.linkedin.com/in/jeancharles-simeon-8a33361b2/)

---

## 🇫🇷 Version française

Une petite appli qui vérifie si un site est prêt pour le **15 mars 2027**, date où Chrome cessera de faire confiance aux autorités de certification qui utilisent une clé P-256, et s'il accepte déjà les connexions post-quantiques.

> Le code est privé pour l'instant. Ce dépôt présente le projet, son fonctionnement et ses résultats.

**Pourquoi.** En décembre 2026, la NSA a demandé aux exploitants de systèmes critiques d'accélérer le passage à la cryptographie post-quantique. L'algorithme touché n'a pas été nommé officiellement, mais P-256 est fortement soupçonné. Un petit commerce n'a pas de moyen simple de savoir si son site est concerné. VigieCert répond en français simple : vert, orange ou rouge.

**Comment ça marche**

1. **Certificats** : une des autorités utilise-t-elle une clé P-256 ? Le certificat est-il valide, et quand expire-t-il ?
2. **Post-quantique** : l'appli envoie un message TLS 1.3 fabriqué à la main qui propose uniquement `X25519MLKEM768`, puis lit la réponse du serveur.
3. Ce qui n'a pas pu être vérifié est marqué « non vérifié », jamais « OK ».

Deux connexions ordinaires par site, rien de plus : ce n'est pas un test d'intrusion.

**Premier vrai test : 10 entreprises autour de Bellegarde-sur-Valserine (31 décembre 2026)**

- Autorité utilisant P-256 : **0 sur 10**
- Connexion post-quantique acceptée : **7 sur 10**
- Certificat valide : **10 sur 10**

Aucune n'est concernée par l'échéance de mars. Dix sites, c'est un très petit échantillon : ça ne dit rien des sites en général. Les noms ne sont pas publiés.

**Un bug trouvé pendant le test.** Un site passait en orange seulement parce que son certificat expirait dans 14 jours, alors que le renouvellement automatique arrive souvent plus tard. La limite est maintenant de 7 jours.

**Limites.** Vert ne veut pas dire que le site est sûr, rouge ne veut pas dire qu'il est piraté. L'appli tourne sur un PC Windows, elle n'est pas encore en ligne.

**Technique.** Node.js sans dépendance externe, HTML/CSS/JavaScript, TLS 1.3, X.509. Réalisé avec l'aide d'une IA (Claude).

**Contact :** contact.webpulselocal@gmail.com · [LinkedIn](https://www.linkedin.com/in/jeancharles-simeon-8a33361b2/) · Journal du projet : [JOURNAL.md](JOURNAL.md)
