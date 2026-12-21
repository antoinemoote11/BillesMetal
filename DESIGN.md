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

## Niveaux procéduraux v4 (retour d'Antoine)
- Niveau 1 : filet recentré et atteignable (déflecteur et rampe alignés dessus).
- À partir du niveau 2, génération procédurale déterministe par niveau :
  circuit parfois inversé en miroir (réservoirs de l'autre côté), rampes
  décalées, rampe supplémentaire dès le niveau 3, plots replacés, moulin
  déplacé/sens et vitesse variables, capacités des réservoirs variables,
  teinte de fond par niveau.
- Validation avant acceptation d'un tracé : aucun croisement, écart minimal
  entre rampes, pentes descendantes, plots hors rampes et réservoirs.
  Tracé invalide = régénéré avec une autre graine.

## Correctif v5 (capture d'écran d'Antoine, niveau 2 miroir)
- Bille coincée dans le moulin : pales raccourcies, moulin éloigné des rampes
  par validation, impulsion réduite.
- Bille stockée sous la planche de la bascule en miroir : hauteur calculée
  sur la pente réelle de la planche, à l'affichage comme à la libération.

## Vrais circuits procéduraux v6 (retour d'Antoine : niveaux 2/3/4 similaires)
Le miroir + décalages ne suffisaient pas. Quatre archétypes de circuits en
rotation (classique, filet central, tube central, bascule centrale) :
réservoirs placés ailleurs, trajet de rampes différent, nom du circuit
affiché sous le niveau. Miroir tous les quatre niveaux, décalages, plots,
moulin, capacités et teinte restent procéduraux et validés.

## Correctif v7 (retour d'Antoine)
Billes traversant le tube après la cascade du filet : capture élargie à
toute la largeur de l'entonnoir, et tube entièrement physique (entonnoir,
verre et trappe sont des parois). Tube plein = la bille rebondit.

## Correctif v8 (capture d'Antoine : 4 billes coincées dans le tube, compteur 0/4)
Quand trop de billes arrivent d'un coup, celles en surnombre entraient dans
le tube plein/en vidange et y restaient coincées. Couvercles physiques en
pente sur le tube et le filet quand ils sont pleins ou se vident : les
billes en trop roulent dessus et continuent. Filet de sécurité : aucune
bille ne peut rester dans le verre du tube.

## Vrai générateur procédural v9 (retour d'Antoine)
Fini les archétypes en rotation. Chaque niveau >= 2 est construit depuis
une graine : positions des réservoirs, rampes d'alimentation, rampes libres
par bandes (nombre, longueur, pente, sens), planche de bascule, moulin,
plots, capacités, teinte. Validation géométrique avant acceptation et
anti-blocage renforcé. Testé en simulation niveaux 1 à 8.

## Correctif v10 (retour d'Antoine)
La bascule libérait ses 3 billes puis en rattrapait deux : immunité de
capture portée à 2,6 s pour les billes libérées par la bascule, éjection
plus franche vers le trou, capture seulement sur une bille qui tombe
vraiment sur la planche.

## Correctif v11
Immunité par réservoir : une bille libérée ne peut pas être recapturée par
le réservoir qui vient de la libérer tant qu'elle n'est pas sortie de sa
zone (remplace le minuteur qui pouvait expirer trop tôt).

## V12 : bascule supprimée
À la demande d'Antoine : la bascule bugue trop, elle est retirée du jeu.
Elle sera remplacée par autre chose plus tard. Antoine adore l'animation
des billes qui disparaissent avec un petit mouvement à la capture.
Direction visuelle demandée : 2.5D, fond joli et animé, qualité.
Maquettes ciel / espace / océan dans visuels-25d/, choix en attente.

## V13 : fonds 2.5D animés, arrière-plan seulement
Précision d'Antoine : on garde nos billes, rampes et réservoirs actuels.
Seul le fond change : ciel / espace / océan en rotation selon le niveau,
parallaxe animée (nuages et îles, étoiles et planètes, bulles et coraux),
voile sombre léger pour la lisibilité du parcours.

## V14 : rampes courbes en serpentin (croquis d'Antoine)
Antoine a dessiné le système de rampes qu'il veut : de longs serpentins
ondulés qui traversent l'écran, sens alterné, chute au bout. Toutes les
rampes sont maintenant des courbes (physique et dessin suivent la courbe),
générées par le procédural et tronquées avant les réservoirs.

## V15 : pièges retirés, seulement les courbes
Demande d'Antoine : enlever les pièges pour l'instant, seulement les
courbes. Filet, tube, moulin et plots retirés ; 6 serpentins pleine
largeur générés par le procédural, pentes franches pour ne pas coincer
les billes dans les ondulations. Code des réservoirs gardé derrière
TRAPS=false pour pouvoir les remettre plus tard.

## V16 : espacement des serpentins
Capture d'Antoine au niveau 7 : bille coincée en poche entre le bout bas
d'un serpentin et la rampe du dessous. Bandes espacées de 90, pente
réduite à 40-48, validation d'écart minimal 36-38 entre rampes.

## V17 : entonnoir tourbillon
Nouveau piège choisi pour les courbes : un entonnoir tourbillon placé
par le procédural sur un côté, entre les serpentins. Les billes qui y
tombent tournent en orbite dedans ; à 4 billes, cascade libérée en
dessous. Capture seulement en vraie chute (vy > 280) pour ne pas
aspirer les billes qui roulent sur les rampes.

## V18 : courbes desserrées, tourbillon aligné
Retour d'Antoine sur la v17 : pas de piège visible et courbes resserrées,
les billes ne passent plus. Passage à 5 serpentins espacés de 105,
écart minimal validé 46-48, et tourbillon aligné sous la chute du
3e serpentin pour être visible et atteignable à chaque niveau.

## V19 : trous bonus
Antoine trouve le jeu trop prévisible et choisit les trous bonus :
trois trous en bas, +1 / +2 / +3 points, valeurs mélangées à chaque
niveau par le procédural, couleurs cuivre/argent/or. Le sol entre les
trous fait rouler la bille vers le trou le plus proche.

## V20 : modèle petites rampes (croquis d'Antoine)
Antoine propose un nouveau modèle : plein de petites rampes en grille
décalée, le hasard fait les choses, et en bas trois zones +1 / +2 / +0
points. Serpentins et tourbillon retirés dans ce modèle, fond animé et
boutons conservés. Petites rampes pentues pour éviter les poches.

## V21 : petites rampes en U, zones vérifiées
Antoine veut les petites rampes bien en petit, en forme de U bien droit,
et de vérifier les trous du bas. Vérification en simulation : l'ancien
sol en pente vers le centre funnelait toutes les billes dans le +2, et
le +0 était converti en +1. Corrigés. Répartition simulée des zones :
14 / 11 / 9, le hasard fonctionne.

## V22 : espace entre U et glisse
Demande d'Antoine : au minimum une bille d'espace entre les U, et des
billes qui glissent plus facilement dessus. Grille régulière à faible
jitter (espace garanti > 40), U moins profond, frottement de roulement
quasi supprimé. Répartition simulée des zones : 19 / 9 / 17.

## V23 : bille dorée unique
Demande d'Antoine : supprimer les boules grise (argent) et cuivrée en
haut, ne garder que la dorée, et adapter les U. Entrée unique au
centre, un seul gros bouton LÂCHER. Les U s'élargissent rangée après
rangée (2, 4, 5 puis 6), première rangée avec passage central.
Répartition simulée des zones depuis le centre : 19 / 12 / 13.

## V24 : bouton Auto
Demande d'Antoine : bouton « Auto » à gauche de la boule jaune en
haut, qui lance une boule toutes les 5 secondes. Bascule on/off,
lancement immédiat à l'activation, voyant vert quand actif.

## V25 : sept zones de points
Demande d'Antoine : remplacer +1/+2/+0 par +0, +1, +0, +5, +0, +1,
+0 de gauche à droite. Le +5 central en doré, plus grand. Simulation :
25 arrivées en +0, 15 en +1, 9 en +5.

## V26 : compteur de billes
Demande d'Antoine : compteur en haut du nombre de billes disponibles,
départ à 50. Compteur à droite de la boule dorée (Auto à gauche),
chaque lancement manuel ou auto consomme une bille, stock sauvegardé
sur le téléphone, à zéro l'Auto s'arrête et « Plus de billes ! »
s'affiche. Règle de recharge à décider avec Antoine.

## V27 : recharge +10 par niveau
Choix d'Antoine : +10 billes à chaque niveau gagné, annoncé sur
l'écran de passage de niveau. Simulation : niveau 4 atteint avec
24 billes restantes sur les 50 de départ.

## V28 : saut alterné des billes coincées
Demande d'Antoine : une bille coincée doit sauter à gauche ou à
droite, en alternant une fois sur deux. Le sens du saut bascule à
chaque déblocage, dans tout le jeu.

## V29 : objectif plafonné à 25 pts
Demande d'Antoine : bloquer les niveaux à 25 pts (objectif 10, 12,
14... plafonné à 25 dès le niveau 9). Simulation demandée : 20
niveaux, objectif forcé à 25 pts, 5 parties soit 100 niveaux.
Moyenne : 25,9 billes par niveau pour atteindre 25 pts (min 7,
max 50 ; certains tracés funnelent vers le +5). Avec la recharge
+10, le stock fond donc d'environ 16 billes par niveau au plafond.

## V30 : zones +2 et écran de lancement Steeball
Demande d'Antoine : les +0 entre le +5 et les +1 deviennent des +2,
soit +0, +1, +2, +5, +2, +1, +0. Nouvelle simulation 5 parties x
20 niveaux à 25 pts : 18,3 billes en moyenne par niveau (min 7,
max 31), contre 25,9 avant. Avec la recharge +10, le stock baisse
donc d'environ 8 billes par niveau au plafond.
Image de lancement fournie par Antoine (logo STEEBALL, boule dorée,
U dorés sur fond étoilé) : plein écran à chaque lancement de
l'appli, disparaît au toucher ou après 3 secondes. Titre et nom
d'appli passent à Steeball.

## V31 : menu et boutique
Demande d'Antoine : après l'image de lancement, un menu Jouer /
Boutique / Quitter. Boutique avec une case « Pub » qui donne
50 billes ; pour les tests, chaque clic donne +50 billes sans pub
réelle, stock sauvegardé. Quitter affiche un écran d'au revoir avec
retour au menu (une PWA ne peut pas se fermer elle-même).

## V32 : bouton Menu en partie, splash raccourci
Demandes d'Antoine : supprimer le texte « Circuit généré... » du
HUD, bouton « Menu » en partie (sous Auto, coupe l'Auto) pour
retourner au menu quand on veut, temps de l'image de lancement
divisé par deux (1,5 s).

## V33 : boutons du bas
Demande d'Antoine : Auto en bas à gauche de LÂCHER, Menu à droite.
Trois boutons alignés en bas : Auto, LÂCHER (réduit), Menu.

## V34 : compteur centré et point de chute déplaçable
Demandes d'Antoine : nombre de billes disponibles entre le niveau
et le nombre de points à faire, en haut ; l'endroit d'où tombe la
bille se déplace de gauche à droite au doigt pour choisir le point
de chute (rail visible, flèches ◀ ▶, limites 60-480). L'Auto lance
depuis la position choisie.

## V35 : bille bloquée récupérée
Choix d'Antoine : une bille qui disparaît après ses sauts de
déblocage retourne dans les billes disponibles (+1 au stock,
sauvegardé, message « Bille récupérée +1 »), plutôt qu'un
relancement automatique.

## V36 : lanceur automatique, question de timing
Antoine a repéré l'exploit : caler le lanceur au-dessus d'un +2
farm les points. Choix : le lanceur bouge tout seul de gauche à
droite sur son rail (150 px/s, rebond aux extrémités), plus de
glisser au doigt. Le joueur lâche au bon moment ; l'Auto lance
où se trouve le lanceur à cet instant.

## V37 : un U au-dessus de chaque zone
Retour d'Antoine : le lanceur qui bouge ne suffit pas. Dernière
rangée complète de 7 U, un exactement au-dessus de chaque zone
+0 +1 +2 +5 +2 +1 +0, jamais de U manquant sur cette rangée :
aucune chute directe vers les points, la bille doit glisser d'un
côté ou de l'autre du U.

## V38 : retour du lanceur manuel + simulations
Demande d'Antoine : enlever le mouvement automatique, garder le
déplacement manuel au doigt, rangée complète de U conservée, et
retenter des simulations. Lanceur calé au-dessus d'une zone,
20 niveaux à 25 pts : tout à gauche 22,0 billes/niveau, +1 gauche
23,5, +2 gauche 21,5, centre +5 20,4, +2 droite 24,9 (contre
23,5 en automatique sans viser). L'exploit du +2 est donc
largement neutralisé par la rangée de U ; viser donne un petit
avantage, pas une machine à points.

## V39 : recharge +15 billes par niveau gagné
Choix d'Antoine après les simulations v38 : recharge montée de
+10 à +15 billes par niveau gagné, annoncée « +15 billes ! ».

## V40 : alternance des sauts par bille
Bug repéré par Antoine : les billes coincées ne changeaient pas
de côté une fois sur deux. Cause : le sens du saut était global,
partagé entre toutes les billes, donc une même bille pouvait
sauter deux fois du même côté si une autre avait sauté entre-temps.
Correctif : chaque bille a son propre sens, qui s'inverse à
chacun de ses sauts, impulsion renforcée.

## V41 : menus doré premium
Antoine trouvait les menus trop simplistes ; 3 maquettes montrées
(A doré premium, B néon arcade, C cuivre et bois, dans
maquettes-menus.png), choix A. Menu, Boutique et écran de sortie :
fond étoilé, rayons dorés tournants, grosse bille dorée flottante
avec halo, logo en relief, boutons avec ombres et reflets, rangées
de U en décoration sous le menu.

## V42 : boutons en partie doré premium
Précision d'Antoine : ce sont les boutons en partie Auto / Menu
(rien à voir avec les écrans de menu) qu'il trouvait simplistes.
Auto, Menu et LÂCHER refaits en doré premium : dégradés, ombres,
reflets, icônes (lecture dans un cercle pour Auto, hamburger pour
Menu), LÂCHER en plein doré avec bille lumineuse, zones de points
en dégradé avec halo.
