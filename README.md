# Quiz Kaynisa

Page web (application installable sur l'écran d'accueil) : un questionnaire de 5 questions qui propose 4 parfums adaptés.

## Où modifier les réglages

Dans `index.html`, bloc `CONFIG` (en haut du script) :

| Réglage | Rôle | État |
|---|---|---|
| `instagramUrl` | Lien de la page Instagram de la marque (icône en haut et bouton des fiches) | **À confirmer** : le lien actuel est `kaynisa_officiel` |
| `whatsapp` | Numéro WhatsApp avec indicatif, sans `+` (ex. `33612345678`) | Vide : le bouton « Commander par WhatsApp » est masqué |
| `statsUrl` | Adresse de collecte des mesures (voir plus bas) | Vide : aucune mesure envoyée |

## Comment le quiz choisit

- **Pour qui** : femme, homme ou « je ne sais pas ». Le filtre garde la catégorie choisie et les mixtes.
- **Parfum connu** : chaque parfum proposé a ses familles réelles (catalogue Olfazeta). Sa famille principale compte double.
- **Ambiance, moment, présence** : chaque réponse ajoute des points à une ou plusieurs familles.
- **Résultat** : la famille la plus forte est affichée avec sa description du catalogue. Les 4 parfums les plus proches sont proposés. Le bandeau « Sélection basée sur vos familles » indique les 2 familles retenues.
- **« Je ne connais pas encore »** : le résultat affiche les prix du format 15 ml.

Le dernier résultat est gardé sur le téléphone du client (sur l'accueil, « Votre dernier résultat »).

## Mesurer ce qui se vend

Les mesures ne contiennent aucune donnée personnelle : la date, le type d'événement (`resultat` ou `fiche`), la famille, les codes produits, et si le client a choisi « je ne connais pas encore ».

Pour les recevoir dans un tableur Google (à faire une fois, avec votre compte Google) :

1. Créez une feuille Google Sheets.
2. Menu **Extensions > Apps Script**, collez ce code, puis **Déployer > Nouveau déploiement > Application web** (accès : « Tout le monde »).
3. Copiez l'adresse obtenue dans `statsUrl`.

```javascript
function doPost(e) {
  var ss = SpreadsheetApp.getActive();
  var s = ss.getSheetByName("Mesures") || ss.insertSheet("Mesures");
  var d = JSON.parse(e.postData.contents);
  s.appendRow([d.date, d.event, d.famille || "", d.codes || d.code || "", d.decouverte ? "oui" : "non", d.nom || ""]);
  return ContentService.createTextOutput("ok");
}
```

Dans la feuille, un tableau croisé dynamique par `famille` et par `nom` donne les familles et les parfums qui ressortent le plus.

## Photos des parfums

Pas encore de photo par parfum. Quand vous en aurez, ajoutez un champ `photo` à chaque parfum du tableau `PRODUCTS` (adresse de l'image) et affichez-le dans la fiche.

## Mise en ligne

Ce dépôt est servi par GitHub Pages. Après chaque mise à jour sur la branche `main`, la publication prend une à deux minutes. Sur le téléphone, le tirage vers le bas recharge la dernière version.
