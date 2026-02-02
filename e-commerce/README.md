# Simulateur de paiement local (Orange Money / Wave)

Ce dépôt contient une petite démo pour valider un panier et simuler des paiements via Orange Money et Wave. Idéal pour le développement local avant d'intégrer les vraies API.

Fichiers ajoutés:
- `checkout.html` : page de paiement côté client (initie le paiement et vérifie le statut).
- `server.js` : serveur Express minimal qui simule la création / vérification / webhook des paiements.
- `package.json` : dépendances pour lancer le serveur.

Comment lancer (Windows PowerShell) :

1) Ouvrez PowerShell dans le dossier du projet (là où se trouve `package.json`).

2) Installez les dépendances :

```powershell
npm install
```

3) Démarrez le serveur :

```powershell
npm start
```

4) Ouvrez votre navigateur à l'URL :

```
http://localhost:3000/checkout.html
```

Flux de test :
- Sur la page `checkout.html`, sélectionnez Orange Money ou Wave, entrez un numéro puis cliquez sur "Payer maintenant".
- Une nouvelle fenêtre `mock-pay` s'ouvrira : cliquez sur "Confirmer" pour simuler un paiement réussi (ou "Décliner" pour échouer).
- La page de checkout fait du polling et affichera le statut final.

Notes pour intégration réelle :
- Orange Money et Wave fournissent des APIs (ou des intégrations par opérateur) nécessitant des identifiants, signatures et webhooks sécurisés. Remplacez les appels au serveur simulé par des appels à vos APIs partenaires.
- Assurez-vous d'utiliser HTTPS et d'implémenter la validation des webhooks côté serveur.
