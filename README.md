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

## Mesurer ce qui se vend (espace administrateur)

Les mesures sont anonymes : date, type d'événement (`resultat` ou `fiche`), famille, codes produits, et « je ne connais pas encore ». Aucun nom ni coordonnée n'est collecté.

Le bouton **Espace gestion** est tout en bas de l'accueil, en petit. Il demande un mot de passe. Les chiffres s'affichent seulement si le mot de passe est juste : c'est votre script Google qui le vérifie, pas la page.

Mise en place, une seule fois (avec votre compte Google) :

1. Créez une feuille Google Sheets, nommée librement.
2. Menu **Extensions > Apps Script**. Supprimez le contenu existant, collez le code ci-dessous.
3. Menu **Paramètres du projet** (roue dentée) > **Propriétés du script** > **Ajouter** : nom `ADMIN_PASSWORD`, valeur : votre mot de passe administrateur.
4. **Déployer > Nouveau déploiement > Application web** : exécuter en tant que vous, accès « Tout le monde ». Copiez l'adresse qui se termine par `/exec`.
5. Collez cette adresse dans `statsUrl` (bloc `CONFIG` de `index.html`).

Si vous modifiez le code plus tard : **Déployer > Gérer les déploiements > Modifier > Nouvelle version**.

```javascript
var SHEET = "Mesures";

function doPost(e) {
  var s = getSheet_();
  var d = JSON.parse(e.postData.contents);
  s.appendRow([d.date, d.event, d.famille || "", d.codes || d.code || "", d.decouverte ? "oui" : "non", d.nom || ""]);
  return json_({ ok: true });
}

function doGet(e) {
  var pass = PropertiesService.getScriptProperties().getProperty("ADMIN_PASSWORD");
  if (!pass || !e.parameter.key || e.parameter.key !== pass) return json_({ error: "forbidden" });
  var rows = getSheet_().getDataRange().getValues().slice(1);
  var out = { resultats: 0, decouverte: 0, familles: {}, affiches: {}, fiches: {}, fiche_nom: {} };
  rows.forEach(function (r) {
    if (r[1] === "resultat") {
      out.resultats++;
      if (r[4] === "oui") out.decouverte++;
      if (r[2]) out.familles[r[2]] = (out.familles[r[2]] || 0) + 1;
      String(r[3]).split(",").forEach(function (c) { if (c) out.affiches[c] = (out.affiches[c] || 0) + 1; });
    }
    if (r[1] === "fiche") {
      var c = String(r[3]);
      out.fiches[c] = (out.fiches[c] || 0) + 1;
      out.fiche_nom[c] = r[5];
    }
  });
  return json_(out);
}

function getSheet_() {
  var ss = SpreadsheetApp.getActive();
  return ss.getSheetByName(SHEET) || ss.insertSheet(SHEET);
}

function json_(o) {
  return ContentService.createTextOutput(JSON.stringify(o)).setMimeType(ContentService.MimeType.JSON);
}
```

Pour changer de mot de passe : modifiez la propriété `ADMIN_PASSWORD`, pas le code.

## Soins beauté

Section « Soins beauté » (bouton sous « Commencer ») : trois questions (type de peau, objectif, pour qui), puis la routine étape par étape avec le produit de chaque étape.

Les produits sont dans le tableau `SOINS` (bloc script de `index.html`). Chaque produit indique sa gamme, son étape (`demaquillant`, `nettoyant`, `gommage`, `masque`, `serum`, `contour`, `creme`, `corps`, `cheveux`), les types de peau et les objectifs concernés, et le public (`femme`, `homme`, `bebe`).

Les noms de gammes et les descriptions viennent des emballages photographiés, dont la lecture automatique a parfois déformé les noms. À relire avant diffusion, y compris les allégations sur la peau, qui doivent rester dans les limites autorisées pour les cosmétiques.

Les photos de routine et de gamme sont dans le dossier `photos/` (une photo par type de peau, plus les gammes bébé et Peptilux). Elles sont affichées en tête de la routine.

## Photos des soins

Une photo par soin, dans `photos/produits/` (nom du fichier = identifiant du soin). Elles sont découpées à la main dans les panneaux du Drive : fonds et bords peuvent être approximatifs, et certaines crèmes montrent la boîte avec le pot. À remplacer par vos photos quand vous les aurez. Ces images viennent des fournisseurs : vérifiez que vous avez le droit de les publier.

## Photos des parfums

Pas encore de photo par parfum. Quand vous en aurez, ajoutez un champ `photo` à chaque parfum du tableau `PRODUCTS` (adresse de l'image) et affichez-le dans la fiche.

## Mise en ligne

Ce dépôt est servi par GitHub Pages. Après chaque mise à jour sur la branche `main`, la publication prend une à deux minutes. Sur le téléphone, le tirage vers le bas recharge la dernière version.
