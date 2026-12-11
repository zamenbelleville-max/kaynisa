# KAYNISA – application (site et questionnaires)

Page unique, servie par GitHub Pages. Elle reprend le contenu du site bio : accueil, histoire, catalogues, questionnaire parfum, soins beauté, contact privé et espace gestion.

## Où modifier

- `index.html`, bloc `CONFIG` : adresse des mesures (`statsUrl`), adresse du paiement (`checkoutUrl`), Instagram, groupe WhatsApp, Snapchat.
- Parfums : tableau `DATA` (code, marque, nom, genre F/H/M, gamme std/lux/lxy, prix 70 ml / 30 ml / 15 ml, familles).
- Soins : tableau `SOINS` (nom, étape, types de peau, objectifs, public, prix, photo).
- Textes, histoire, catalogues et liens Chogan : directement dans le HTML de l'accueil.
- Photos : `photos/bio` (site), `photos/produits` (soins), `photos/routine-*` et `photos/gamme-*` (routines).

## Mesures (espace gestion)

- Mot de passe : propriété `ADMIN_PASSWORD` du script Google (voir ci-dessous).
- Chaque résultat parfum enregistre la famille dominante et les 3 parfums proposés.
- Chaque message copié enregistre les parfums concernés (« parfums demandés »).
- Le parcours d'achat est aussi enregistré, colonne B de la feuille : `ajout_boutique`, `ajout_quiz` et `ajout_soin` (ajout au panier), `paiement` (clic sur Payer), `commande` (paiement réussi), `annulation`. La colonne F donne le montant des articles, hors livraison. Rien à redéployer pour ça.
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

## Boutique et paiement (Stripe)

- La boutique se construit à partir du site : parfums (`DATA`), Mythologik (`MYTH` et la fonction `buildBoutique`), soins avec prix (`SOINS`, champ `prix`). Un prix modifié sur le site apparaît dans la boutique.
- Le montant débité vient de la table `CAT` de `backend/paiement.gs`. **Si vous changez un prix, changez-le aussi dans cette table**, puis redéployez le script.
- Tant que `checkoutUrl` est vide, le bouton « Payer » affiche « Paiement bientôt disponible ».

Mise en place, une seule fois, en mode test :

1. Dans Stripe, activez le mode test. Dans **Développeurs > Clés API**, copiez la clé secrète de test (elle commence par `sk_test_`). Ne la collez jamais dans le code ni dans un message.
2. Google Apps Script : **Nouveau projet**, supprimez le contenu, collez le contenu de `backend/paiement.gs`.
3. **Paramètres du projet** > **Propriétés du script**, ajoutez :
   - `STRIPE_SECRET_KEY` = la clé `sk_test_…`
   - `SITE_URL` = `https://zamenbelleville-max.github.io/kaynisa/` (avec le `/` final)
4. **Déployer** > **Nouveau déploiement** > **Application web** : exécuter en tant que vous, accès « Tout le monde ». Copiez l'adresse qui se termine par `/exec` et transmettez-la pour `checkoutUrl`.
5. Test : ajoutez un produit au panier, payez avec la carte `4242 4242 4242 4242`, une date future et un CVC quelconque. Le total doit être celui des articles + 5,90 € de livraison.

Les frais de livraison (5,90 € en France) sont fixés dans `backend/paiement.gs` (`FRAIS_LIVRAISON_CENTS`) et affichés dans le panier (`CONFIG.livraisonCents` dans index.html). Si vous changez le tarif, changez les deux, puis redéployez le script.

Passer en paiement réel (clé `sk_live_…`) seulement après avoir publié les mentions légales, les conditions de vente, la politique de livraison et le droit de rétractation, et une fois le compte Stripe vérifié.

## Catalogues (lecteur intégré)

- Le lecteur de l'appli affiche des images, une par page, dans `catalogues/<nom>/` : `p-01.jpg`, `p-02.jpg`, etc.
- Chaque catalogue est déclaré dans `CATALOGUES` (index.html) : titre, dossier, nombre de pages.
- Le lien de la carte s'écrit : `href="#" data-cat="<nom>"`. Les catalogues sans dossier gardent leur lien Chogan.
- Pour convertir un PDF en pages : `pdftoppm -jpeg -jpegopt quality=75 -scale-to-x 1000 -scale-to-y -1 fichier.pdf catalogues/<nom>/p`
- Sur le téléphone : glisser pour changer de page, toucher le bord droit ou gauche, croix pour fermer.

## Mise en ligne

Branche `main` : GitHub Pages publie en une à deux minutes. Sur le téléphone, tirer vers le bas en haut de la page charge la dernière version.

Les photos des soins sont découpées dans les panneaux fournisseurs : à vérifier avant publication (droits d'utilisation), et à remplacer par vos propres photos quand vous les aurez.
