# Enquête entreprises — individualisation des parcours (BTP CFA Occitanie)

Application web statique (un seul fichier `index.html`, pas de build) pour :
- l'**espace Formateur** : ajouter un apprenti (nom, filière, entreprise, maître d'apprentissage), générer un lien unique par apprenti, suivre qui a répondu ;
- l'**espace Entreprise** : le maître d'apprentissage ouvre son lien, répond au questionnaire (9 questions, ~10 minutes), lié au nom de son apprenti.

Ouverte à **toutes les filières** du CFA (pas seulement maths) : chaque filière a sa couleur, reprise de la charte graphique BTP CFA Occitanie.

## Essayer en local

```powershell
npx http-server enquete-entreprises -p 4321 -c-1
```

Puis ouvrir `http://localhost:4321`.

## Code d'équipe (espace Formateur)

Le code d'entrée de l'espace Formateur est `individualisation2027`, à changer directement dans `index.html` (variable comparée dans `renderFormateurGate`) et à partager uniquement aux collègues formateurs qui pilotent l'enquête dans leur filière. Ce n'est **pas** une vraie authentification : juste un filtre pour éviter qu'un visiteur de passage tombe dessus. Les réponses des entreprises ne sont, elles, accessibles qu'avec le lien unique de l'apprenti concerné.

## Données

L'application réutilise le **même projet Firebase que Math Suivi** (`mathsuivi-cfa`), dans une collection séparée `enquetes_entreprises` (un document par apprenti). Cela évite de recréer un compte, mais cela veut dire que les règles de sécurité Firestore actuelles de ce projet (assez ouvertes, comme déjà signalé pour Math Suivi) s'appliquent aussi ici : à resserrer en même temps que le chantier de sécurité déjà prévu sur Math Suivi.

## Déploiement

Même logique que Math Suivi : héberger ce dossier sur Netlify (glisser-déposer le dossier, ou un nouveau site relié à un dépôt Git) ou sur Firebase Hosting. Aucune étape de build n'est nécessaire.

## Charte graphique

Couleurs et police reprises de `CHARTE GRAPHIQUE 2025.pdf` (BTP CFA Occitanie) :
- Noir profond `#000000`, Gris moyen `#3F4648`, Gris léger `#D1D3D5`, Jaune `#FFED00`, Blanc `#FFFFFF`.
- Couleurs filières (Gros Œuvre, Électricité, Menuiserie, Piscine, Génie Climatique, Travaux Publics, Finition, Métallerie, Maintenance des Bâtiments, Études et Encadrements) reprises de la charte.
- Police officielle **Dax** (propriétaire, non disponible gratuitement) : remplacée ici par **Poppins** (titres) et **Inter** (texte courant), deux polices Google Fonts proches dans l'esprit. Le logo est reconstitué en CSS/SVG (losange jaune + bandes grises) en attendant le fichier officiel du Sharepoint.
