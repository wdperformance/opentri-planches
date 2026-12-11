# Brief : générer les planches Opentri sur Higgsfield

À coller tel quel à l'autre Claude, avec en pièces jointes prompts-planches.md et les 6 images de réf.

---

Tu génères des planches d'images clés pour des réels Instagram Opentri (média triathlon). Les personnages sont semi-réalistes, presque photographiques, détourés ensuite sur fond vert puis animés.

## Pièces jointes
- prompts-planches.md : 23 planches numérotées. Chaque bloc contient le prompt complet, les réfs à joindre et le nom du fichier de sortie.
- Réfs : marc-planche-da.jpg, aurelie-planche-da.jpg, william-planche-da.png, reference-style-sans-personnage.jpg, P2A-0a.png (sprinter), P2A-0b.png (bodybuilder).

## Réglages pour chaque génération
- Modèle : Nano Banana Pro.
- Format 16:9, meilleure résolution disponible, 1 image par prompt.
- Joindre les réfs indiquées, dans l'ordre indiqué (image 1, image 2).
- Coller le prompt du bloc en entier, sans le modifier.

## Ordre et dépendances
- Respecter l'ordre 1 à 23.
- B2 a besoin de la planche B1 en image 2 : générer B1 d'abord.
- J a besoin de la planche E en image 2 : générer E d'abord.
- P2A-1 et P2A-2 utilisent les fiches sprinter et bodybuilder fournies.

## Contrôle avant de passer à la suivante
Relancer une fois si l'un de ces points n'est pas respecté :
- même visage et même tenue que la réf ;
- rendu semi-réaliste, pas d'illustration ni de cartoon ;
- fond vert uni (sauf N et O, qui ont un fond sombre) ;
- personnages tournés vers la droite, marge au-dessus de la tête, rien de coupé ;
- logo : logo complet Opentri sur la poitrine seulement, jamais le symbole seul ailleurs ;
- bon nombre d'images dans la grille, numérotées.

## Livraison
- Télécharger chaque planche réussie sous le nom indiqué (A.png, T.png, etc.).
- Tout ranger dans un seul dossier sur le Mac : Téléchargements/planches-higgsfield/.
- À la fin, lister les planches obtenues, relancées ou ratées.
