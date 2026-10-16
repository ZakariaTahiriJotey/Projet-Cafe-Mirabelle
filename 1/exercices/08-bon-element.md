# Choisir le bon élément

Pour chaque information à collecter, indiquez **l'élément HTML** à utiliser et, si besoin, son `type` et les attributs importants.

| N° | Information à collecter | Élément / `type` / attributs |
|---|---|---|
| 1 | Une adresse e-mail | Input / email / id, name |
| 2 | Une date de naissance | Input / date / id, name, min, max |
| 3 | Le pays de résidence (liste d'environ 200 pays) | Input / text / id, name |
| 4 | L'acceptation, obligatoire, des conditions d'utilisation | Input / radio <!-- checkbox --> / id, name, value, required |
| 5 | Un commentaire libre sur plusieurs lignes | Textarea / id, name |
| 6 | Une note de satisfaction de 1 à 5 | Input / number / min, max, step |
| 7 | Un mode de paiement (carte, virement ou espèces), un seul choix | Input / radio / id, name |
| 8 | Des centres d'intérêt, plusieurs choix possibles | Input / checkbox / id, name, value |
| 9 | Un mot de passe | Input / password / id, name |
| 10 | Une photo de profil à envoyer | Input / file / id, name <!-- avec attribut = post et enctype = multipart/form-data --> |