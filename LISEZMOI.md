# État des trois sites de tie-app.fr

Ce dépôt ne contient qu'un fichier qui compte : **etat.json**. Le site le lit (en moins de 5 minutes) pour savoir, pour chaque site, ce qu'il doit montrer.

- `tie` : le site Tie (tie-app.fr)
- `plus` : le site Tie+ (tie-app.fr/plus)
- `pro` : le site Tie Pro (tie-app.fr/pro)

Chaque site prend une de ces quatre valeurs, écrites exactement ainsi, entre guillemets :

| Valeur | Ce que voient les visiteurs |
|---|---|
| `"ouvert"` | Le site normal. |
| `"perturbe"` | Le site normal, avec un bandeau en haut : le service est perturbé. |
| `"bientot"` | Le site normal, avec un bandeau en haut : bientôt disponible. |
| `"coupe"` | La page « momentanément indisponible » ; les robots reçoivent « indisponible temporairement » (503). |

Une valeur inconnue, un fichier illisible ou GitHub injoignable : le site reste **ouvert**.
