# Billes Métal — prototype (nom de travail)

Validé par Antoine le 21 déc. 2026 à partir de la maquette B.

- Mobile portrait 9:16, 3 boutons en bas : Gauche (Argent), Milieu (Or), Droite (Cuivre).
- La bille part de l'entrée correspondante en haut et doit arriver dans le trou en bas.
- Objectif de billes réussies pour passer au niveau suivant (10 au niveau 1, +2 par niveau).
- Rampes fines qui se suivent en circuit, mais les pièges/réservoirs ne sont pas obligatoires :
  plots de bifurcation aux entrées, léger hasard au départ, moulin rotatif, vitesse qui peut
  faire traverser la bascule. Une bille peut donc rater un réservoir et continuer son chemin.
- Peu de billes perdues : les pentes du bas ramènent vers le trou.
- Réservoirs qui donnent un avantage quand ils sont pleins :
  - Filet 6/6 : libère ses billes sur la rampe suivante, en cascade.
  - Tube 5/5 : libère ses billes une à une vers la rampe du bas.
  - Bascule 3/3 : bascule et envoie ses billes vers le trou.
- Billes Or / Argent / Cuivre, saturation modérée, éléments petits et nombreux.
- PWA installable, sauvegarde du niveau sur le téléphone, mise à jour automatique.

## Correctif v2 (retour d'Antoine)
- La bille cuivre traversait le filet : capture du filet et du tube quelle que
  soit la vitesse, parois physiques sur les poteaux du filet et du tube.
- Rampes qui se chevauchaient : tracé refait, chaque rampe se termine au-dessus
  du début de la suivante, aucun croisement, écart minimal vérifié entre rampes.
- Déflecteur sous l'entrée cuivre pour que le filet ne soit pas obligatoire.

## Physique v3 (retour d'Antoine)
- Vitesse sur les rampes trop linéaire et lente : gravité plus que doublée
  (980 -> 2100), frottement de roulement quasi supprimé, pentes accentuées.
  L'accélération suit la pente (g x sin de l'angle) : la bille part doucement
  en haut d'une rampe et arrive vite en bas.
