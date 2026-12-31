# Journal de bord

## 31 décembre 2026

- **Idée** : mesurer si les sites d'entreprises locales sont prêts pour l'abandon de P-256 par Chrome, le 15 mars 2027.
- **V0, script** : premier test en ligne de commande avec OpenSSL.
- **V1, appli** : page avec bouton « Tester », liste de sites, résultats en vert, orange ou rouge, bouton « Masquer les noms » et export pour Excel.
- **Tests** : 5 serveurs d'essai, puis l'écran en format ordinateur et téléphone.
- **Nom** : VigieCert.
- **Premier vrai test** : 10 sites, 7 acceptent le post-quantique, 0 dépend d'une autorité P-256.
- **V1.1, correction** : l'alerte d'expiration passe de 15 à 7 jours, pour éviter une fausse alerte avant le renouvellement automatique.
