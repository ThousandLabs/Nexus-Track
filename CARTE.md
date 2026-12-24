# Carte du code : Nexus Track
Tout est dans `index.html` (appli, traductions, guide) ; `sw.js` gère le hors ligne.

| Sujet | Repère à chercher dans index.html |
|---|---|
| Icônes à la place des emojis | `var M={` |
| Traduction anglaise | `var TLL_EN={` (`{}` = texte, `{#}` = nombre) |
| Activation, essai | `checkCode`, `trialInfo` |
| Données et nettoyage | `defaultDB`, `cleanData` |
| Paiements partiels | `paysOf`, `restOf`, `addPay` |
| Clients débiteurs | `function debtors`, `vCredits`, `debtorSheet`, `collectForm` |
| Stock | `stockOf`, `stockFields`, `stockLow` |
| Calculs du bilan | `function stats` |
| Reçu en image | `drawReceipt`, `receiptSheet` |
| Synchro | `const CLOUD=`, `buildPackage`, `doImport` |
| Écrans | `vHome`, `vSales`, `vCharges`, `vTeam`, `vMore`, `vAgenda` |
| Boutons, formulaires | `const ACT={`, `const FORMS={` |
| Guide | `function vGuide` |
| Site de secours : adresses, clés reprises, transfert | `secours.js` › `CLES`, `LIC`, `TLSEC` ; page d'arrivée `secours.html` |

À chaque changement visible : guide, `TLL_EN`, `VERSION`, `CACHE` dans `sw.js`, brochure PDF.

Pièges : une vente « paid » est soldée même sans versement (anciennes ventes) ; le stock est un comptage daté moins les ventes saisies depuis, ne pas le décrémenter ; ne pas appeler `closeModal()` juste avant `modal()` (retour d'historique).

Contrôle : `node .github/verifier.mjs`. Publication : GitHub Pages à chaque envoi.

Copie de secours : https://thousandlabs.pages.dev/Nexus-Track/ (Cloudflare), refaite toute seule quelques minutes après chaque envoi sur `main` par le programme « miroir » du compte Cloudflare.
