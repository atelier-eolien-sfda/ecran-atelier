# Écran atelier – BTS MS option Éolien

Affichage dynamique de l'atelier du Lycée Saint-François d'Assise (La Roche-sur-Yon), diffusé sur Yodeck.

- `index.html` : moteur d'affichage (programme horaire lundi → vendredi, 8 h – 17 h, fermé pendant les vacances scolaires de la zone B et les jours fériés).
- `contenu.json` : contenu du jour (météo, actualités, sécurité, technique de maintenance, menu), mis à jour chaque matin.

Animations de la section Maintenance (champ `animation` de `contenu.json`) : `etoile` (serrage), `roulement`, `cadenas` (consignation), `alignement`, `verin` (vérin hydraulique), `courroie` (tension d'une courroie).

Aperçu d'une plage horaire : ajouter `#h8`, `#h9`, `#h10`, `#h11`, `#h12` ou `#h16` à l'adresse.

## Écrans spéciaux (portes ouvertes, évènements)

`evenements.json` décrit des écrans spéciaux qui prennent la place du programme habituel à une date et sur une plage horaire données (même un samedi ou un jour férié). Pour en ajouter un : copier un bloc de la liste `evenements`, changer `id`, `date` (AAAA-MM-JJ), `de` et `a` (HH:MM), `nom` et la liste `pages`.

Types de pages : `accueil` (titre, texte, puces), `formation` (titre, points, faits), `animation` (`anim` = etoile, roulement, cadenas, alignement, verin, courroie), `galerie` (3 images avec origine), `parcours` (étapes).

Aperçu : ajouter `#ev` à l'adresse (ou `#ev=portes` pour un évènement dont l'id contient « portes »).
