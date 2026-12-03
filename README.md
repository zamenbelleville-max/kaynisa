# KAYNISA – application (site et questionnaires)

Page unique, servie par GitHub Pages. Elle reprend le contenu du site bio : accueil, histoire, catalogues, questionnaire parfum, soins beauté, contact privé et espace gestion.

## Où modifier

- `index.html`, bloc `CONFIG` : adresse des mesures (`statsUrl`), Instagram, groupe WhatsApp, Snapchat.
- Parfums : tableau `DATA` (code, marque, nom, genre F/H/M, gamme std/lux/lxy, prix 70 ml / 30 ml / 15 ml, familles).
- Soins : tableau `SOINS` (nom, étape, types de peau, objectifs, public, prix, photo).
- Textes, histoire, catalogues et liens Chogan : directement dans le HTML de l'accueil.
- Photos : `photos/bio` (site), `photos/produits` (soins), `photos/routine-*` et `photos/gamme-*` (routines).

## Mesures (espace gestion)

- Mot de passe : propriété `ADMIN_PASSWORD` du script Google (voir ci-dessous).
- Chaque résultat parfum enregistre la famille dominante et les 3 parfums proposés.
- Chaque message copié enregistre les parfums concernés (« parfums demandés »).
- Les chiffres ne s'affichent qu'avec le bon mot de passe : c'est le script qui vérifie.

Mise en place du script, une seule fois (avec votre compte Google) :

1. Créez une feuille Google Sheets.
2. Menu **Extensions > Apps Script**. Supprimez le contenu existant, collez le code ci-dessous.
3. **Paramètres du projet** > **Propriétés du script** > **Ajouter** : `ADMIN_PASSWORD` = votre mot de passe.
4. **Déployer > Nouveau déploiement > Application web** : exécuter en tant que vous, accès « Tout le monde ». Copiez l'adresse qui se termine par `/exec` dans `statsUrl`.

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

## Mise en ligne

Branche `main` : GitHub Pages publie en une à deux minutes. Sur le téléphone, tirer vers le bas en haut de la page charge la dernière version.

Les photos des soins sont découpées dans les panneaux fournisseurs : à vérifier avant publication (droits d'utilisation), et à remplacer par vos propres photos quand vous les aurez.
