# Écran atelier – BTS MS option Éolien

Affichage dynamique de l'atelier du Lycée Saint-François d'Assise (La Roche-sur-Yon), diffusé sur Yodeck.

- `index.html` : moteur d'affichage (programme horaire lundi → samedi, 8 h – 17 h).
- `contenu.json` : contenu du jour (météo, actualités, sécurité, technique de maintenance, menu), mis à jour chaque matin.

Animations de la section Maintenance (champ `animation` de `contenu.json`) : `etoile` (serrage), `roulement`, `cadenas` (consignation), `alignement`, `verin` (vérin hydraulique), `courroie` (tension d'une courroie).

Aperçu d'une plage horaire : ajouter `#h8`, `#h9`, `#h10`, `#h11`, `#h12` ou `#h16` à l'adresse.
