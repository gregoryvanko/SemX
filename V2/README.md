# SemX V2 — cadre en bois

Deuxième version de la partie mécanique de SemX. Le réservoir, le bac et les godets imprimés de [V1](../V1/README.md) sont remplacés par un bac à semis du commerce, posé sur un cadre en bois. Le réservoir d'eau se glisse sous le bac, et les panneaux LED de V1 sont suspendus au-dessus, à une hauteur réglable. L'électronique, le [circuit imprimé](../PCB/README.md) et le [firmware](../PlatformIO/README.md) ne changent pas.

![Cadre en bois avec le bac, le réservoir et les panneaux LED](CAD/images/cadre_vue.png)

## Principe

- **Quatre montants** en tasseau de 20 × 40 mm servent à la fois de pieds et de colonnes pour l'éclairage.
- **Deux ceintures** en tasseau, vissées autour des montants, les relient entre eux et rendent la structure stable : la ceinture basse, dont le dessous est à 150 mm de la table, et la ceinture haute, au ras du haut des montants.
- **Un porte-bac** de quatre lattes en tasseau, posées à plat sur la ceinture basse, porte le bac, dont le fond est à 210 mm de la table.
- **Le réservoir** passe sous la ceinture basse avant et se glisse sous le bac par l'avant.
- **Le cadre lumière** est fait de deux côtés, dans la largeur, et de deux barres posées dessus, dans la longueur. Les quatre panneaux LED sont plaqués sous les barres, entre les côtés, par 16 petits clips imprimés en 3D, un à chaque coin, glissés sur les bouts des barres. Le cadre coulisse entre les montants et repose sur quatre goupilles imprimées en 3D, qui traversent les montants percés tous les 30 mm.
- **Le boîtier de l'électronique** de V1 est debout au coin arrière droit, glissé dans un support imprimé en 3D, posé sur la ceinture basse et vissé dans le montant.

Encombrement : 475 × 340 × 660 mm, ceintures comprises, et 435 × 300 mm entre les ceintures. Avec le boîtier de l'électronique et son support, au coin arrière droit, l'emprise au sol est de 478 × 390 mm. Dans la largeur, l'extérieur des montants est aligné sur la longueur des panneaux LED (300 mm) : les bouts des panneaux, des barres et des côtés du cadre lumière arrivent au ras des montants. Toutes les pièces de bois sont taillées dans du tasseau raboté de 20 × 40 mm.

## Éléments du commerce

| Élément | Dimensions | Remarque |
|---|---|---|
| Bac à semis en plastique | Intérieur : 340 × 205 mm au fond, 355 × 220 mm en haut. Extérieur en haut, rebord compris : 375 × 240 mm. Hauteur : 60 mm | Posé à plat sur les lattes du porte-bac |
| Réservoir d'eau | 255 × 184 × 140 mm | Reçoit la pompe immergée |
| Panneaux LED (ceux de V1) | 4 panneaux de 300 × 80 × 1 mm | Tenus par 16 clips imprimés, voir [Clips des panneaux](#clips-des-panneaux-imprimés) |
| Boîtier de l'électronique (celui de V1) | 100 × 125 × 61,4 mm, couvercle compris : 62,8 mm | Imprimé à partir de [`V1/STL/`](../V1/STL/), voir [V1](../V1/README.md#boîtier-de-lélectronique) |

Le modèle suppose une paroi de 2 mm et un rebord plat de 3 mm pour le bac : seules les cotes mesurées comptent pour le cadre.

## Liste de débit

| Repère | Pièce | Quantité | Matériau | Longueur | Usinage |
|---|---|---|---|---|---|
| 1 | Montant | 4 | Tasseau raboté 20 × 40 mm | 660 mm | 10 trous Ø 8 traversant les 20 mm, voir [Perçage des montants](#perçage-des-montants) |
| 2 | Ceinture basse latérale | 2 | Tasseau raboté 20 × 40 mm | 300 mm | Posée sur chant, contre l'extérieur des montants |
| 3 | Ceinture basse avant ou arrière | 2 | Tasseau raboté 20 × 40 mm | 475 mm | Posée sur chant, contre l'extérieur des montants |
| 4 | Latte du porte-bac | 4 | Tasseau raboté 20 × 40 mm | 475 mm | Posée à plat sur les ceintures basses latérales |
| 5 | Côté du cadre lumière | 2 | Tasseau raboté 20 × 40 mm | 300 mm | Posé sur chant ; 2 trous Ø 8 traversant les 20 mm, à 20 mm de chaque bout et à mi-hauteur |
| 6 | Barre du cadre lumière | 2 | Tasseau raboté 20 × 40 mm | 393 mm | Posée à plat sur les côtés |
| 7 | Ceinture haute avant ou arrière | 2 | Tasseau raboté 20 × 40 mm | 475 mm | Posée sur chant, contre l'extérieur des montants |
| 8 | Ceinture haute latérale | 2 | Tasseau raboté 20 × 40 mm | 300 mm | Posée sur chant, contre l'extérieur des montants |

Soit 9,03 m de tasseau, qui se débitent dans cinq longueurs de 2 m (660 + 660 + 660, 660 + 475 + 475 + 300, 475 + 475 + 475 + 475, 475 + 475 + 393 + 393, 300 + 300 + 300 + 300 + 300), en comptant 3 mm par trait de scie. Le pin ou le sapin conviennent. Une finition à l'huile ou au vernis, surtout sur les lattes du porte-bac, résiste mieux à l'humidité du bac.

Les goupilles sont imprimées : voir [Goupilles imprimées](#goupilles-imprimées).

Quincaillerie : 64 vis à bois 4 × 40 mm (24 par ceinture, 8 pour les lattes du porte-bac, 8 pour le cadre lumière), et de la colle à bois. Pour le support du boîtier de l'électronique : 2 à 4 vis à bois à tête fraisée 4 × 25 mm.

Orientation des tasseaux :

- **Montants** : face de 40 mm vers la gauche et la droite. Les trous Ø 8 traversent les 20 mm et laissent 16 mm de bois de chaque côté, et les 40 mm raidissent la structure dans le sens avant-arrière.
- **Ceintures et côtés du cadre lumière** : sur chant, 40 mm de haut, pour ne pas fléchir.
- **Lattes du porte-bac** : à plat, 40 mm de large, pour porter le fond du bac.
- **Barres du cadre lumière** : à plat, 40 mm de large, posées sur les côtés, pour porter les panneaux, pincés contre leur dessous par les clips.

### Plan coté des pièces

Chaque pièce est dessinée vue sur sa face de 40 mm, avec sa longueur, ses perçages, ses vis et l'emplacement des pièces qui s'y fixent : hachures bleues ou orange pour une pièce vissée contre la face, bande verte numérotée pour une pièce posée sur le dessus (par exemple les lattes 4 sur les ceintures basses latérales 2, ou les barres 6 sur les côtés 5). Les cotes partent du bout gauche de la pièce. Une version à imprimer pour l'atelier est dans [`plan_pieces_bois.pdf`](plan_pieces_bois.pdf).

![Plan coté des pièces en bois](CAD/images/cadre_pieces_cotes.png)

## Montage

![Vue éclatée : montants, ceinture basse, lattes du porte-bac, réservoir, bac, panneaux LED et clips, cadre lumière, goupilles et ceinture haute](CAD/images/cadre_eclate.png)

Les numéros renvoient à la liste de débit et au [plan coté](#plan-coté-des-pièces). De bas en haut : montants et ceinture basse, réservoir (sorti vers l'avant), lattes du porte-bac (soulevées), bac, panneaux et clips, cadre lumière et goupilles, ceinture haute (soulevée).

### Ceintures basse et haute

Les deux ceintures entourent les quatre montants, vissées contre leurs faces extérieures. Elles se montent de la même façon : seule leur hauteur change. Avec elles, chaque côté et chaque face de la structure forment un rectangle fermé, ce qui l'empêche de se déformer en parallélogramme.

![Ceinture haute : coin assemblé, et ceinture écartée des montants avec ses vis](CAD/images/cadre_detail_ceinture.png)

- **Ceintures latérales** (2 en bas, 8 en haut ; 300 mm) : sur chant, contre les faces extérieures de 40 mm des montants, au ras de leurs bouts avant et arrière.
- **Ceintures avant et arrière** (3 en bas, 7 en haut ; 475 mm) : sur chant, contre les faces extérieures de 20 mm des montants. Elles débordent de 20 mm de chaque côté pour couvrir les bouts des ceintures latérales.
- **Hauteurs** : le dessous de la ceinture basse est à 150 mm du bas des montants, le dessus de la ceinture haute au ras du haut des montants.

1. Percer les montants (1) avant tout assemblage : voir [Perçage des montants](#perçage-des-montants).
2. Visser chaque ceinture latérale, basse (2) puis haute (8), contre deux montants : deux vis 4 × 40 mm par montant, l'une au-dessus de l'autre, et de la colle. Vérifier l'équerre entre la ceinture et les montants. Les trous des montants doivent se trouver sur les faces de 40 mm, celles qui reçoivent les ceintures latérales.
3. Visser les ceintures avant et arrière, basses (3) puis hautes (7) : deux vis 4 × 40 mm dans chaque montant, et deux dans le bout de chaque ceinture latérale, toujours avec de la colle. Faire des avant-trous de Ø 2,5 mm, surtout dans les bouts des ceintures latérales, à 10 mm du bord.
4. Avant que la colle prenne, vérifier que la structure est d'équerre en mesurant les diagonales du dessus et de chaque côté, qui doivent être égales deux à deux.

Il faut 24 vis par ceinture : 8 par ceinture avant ou arrière et 4 par ceinture latérale. Elles traversent les 20 mm de la pièce et entrent de 20 mm dans le bois.

### Porte-bac

Poser les quatre lattes du porte-bac (4), à plat, sur les ceintures basses latérales (2), au ras de leur face extérieure. Les lattes passent entre les montants avant et arrière, avec 5,5 mm de jeu. Leurs axes sont à 40 et 84,5 mm de part et d'autre du milieu : les deux lattes extérieures arrivent au bord du fond du bac (209 mm), et les deux du milieu laissent entre elles une fente de 40 mm pour le trop-plein. Il reste 4,5 mm entre une latte du milieu et sa voisine. Visser chaque latte dans les ceintures, une vis 4 × 40 mm à chaque bout, après un avant-trou.

![Porte-bac et réservoir vus de l'avant, sans le bac](CAD/images/cadre_reservoir.png)

Le réservoir passe sous la ceinture basse avant, avec 10 mm de marge en hauteur, et se glisse sous le bac. Il reste 70 mm de chaque côté entre le réservoir et les montants.

Le cadre lumière reste à l'intérieur des montants : la ceinture haute ne le gêne pas, et au plus haut, son dessus reste 10 mm sous elle. Les goupilles du trou le plus haut passent 46 mm sous la ceinture haute et se saisissent facilement.

### Cadre lumière

1. Poser les deux barres (6), à plat, sur les deux côtés (5) posés sur chant, au ras des bouts des côtés et de leur face extérieure : leurs bords extérieurs sont alors à 300 mm l'un de l'autre, la longueur des panneaux. Deux vis 4 × 40 mm par croisement, de haut en bas à travers la barre, et de la colle. Vérifier l'équerrage avant que la colle prenne.
2. Vérifier que le cadre entre entre les montants avec environ 1 mm de jeu de chaque côté. Il se met en place par l'avant, en le glissant à plat entre les deux montants avant (393 mm de large pour 395 mm de passage), entre les deux ceintures.
3. Retourner le cadre, barres sur la table : les panneaux se posent alors à plat dans le cadre, LED vers le haut, dans le sens avant-arrière, leurs bouts au ras des bords extérieurs des barres, avec 8 mm d'écart entre deux panneaux. Les panneaux se logent entre les côtés, avec 4,5 mm de jeu de chaque côté. Glisser un [clip](#clips-des-panneaux-imprimés) sur chaque coin, puis remettre le cadre à l'endroit.

![Dessous du cadre lumière : panneaux et clips, deux panneaux retirés](CAD/images/cadre_detail_panneaux.png)

Les quatre panneaux couvrent 344 mm sur les 355 mm de longueur intérieure du bac, et 300 mm sur ses 220 mm de largeur : les bouts des panneaux dépassent de 40 mm à l'avant et à l'arrière.

### Réglage de la hauteur

![Coin du cadre lumière, tenu par une goupille](CAD/images/cadre_detail_goupille.png)

Chaque goupille traverse le montant, de l'extérieur vers l'intérieur, et entre de 17 mm dans le côté du cadre lumière, épais de 20 mm. Sa poignée reste à l'extérieur, en butée contre le montant. Pour changer de hauteur : tenir le cadre, retirer les quatre goupilles par leur poignée, déplacer le cadre en le gardant horizontal, puis remettre les goupilles dans les trous de même hauteur.

![Cadre lumière aux hauteurs minimale et maximale](CAD/images/cadre_hauteurs.png)

La face LED se règle sur 10 positions, de **49 à 319 mm au-dessus du bord du bac**, tous les 30 mm. Au plus bas, le dessous des côtés du cadre passe 10 mm au-dessus du rebord du bac.

### Perçage des montants

Chaque montant reçoit 10 trous Ø 8, qui traversent ses 20 mm de la face intérieure vers la face extérieure (axe gauche-droite), au milieu de la face de 40 mm. Hauteurs des axes depuis le bas du montant :

300, 330, 360, 390, 420, 450, 480, 510, 540 et 570 mm.

Percer les quatre montants ensemble, serrés côte à côte par leurs faces de 40 mm, ou au moins avec un gabarit, pour que les trous soient à la même hauteur sur tous. Utiliser une perceuse à colonne ou un guide de perçage, et une planche martyre pour éviter les éclats en sortie.

## Goupilles imprimées

![Goupille posée sur son méplat, comme sur le plateau d'impression](CAD/images/cadre_goupille.png)

Les quatre goupilles qui tiennent le cadre lumière s'impriment à partir de [`STL/goupille_cadre_lumiere.stl`](STL/goupille_cadre_lumiere.stl). Imprimer 4 goupilles, plus 1 de rechange.

- **Tige** : Ø 7,7 mm, soit 0,15 mm de jeu par côté dans les trous de Ø 8. Elle mesure 38 mm sous la poignée : 20 mm dans le montant, 1 mm de jeu, puis 17 mm dans le côté du cadre lumière. Sa pointe est chanfreinée de 1 mm pour entrer facilement.
- **Méplat** de 0,5 mm sous toute la longueur : la goupille s'imprime couchée, couches dans le sens de la tige, ce qui la rend bien plus résistante au cisaillement qu'une goupille imprimée debout.
- **Poignée** de 10 × 16 mm, de la même épaisseur que la tige (7,2 mm). Elle sert à saisir la goupille et fait butée contre le montant, car elle est plus large que le trou.

Encombrement : 48 × 16 × 7,2 mm, environ 3,6 g de PETG par goupille.

Impression (Bambu Studio, imprimante Bambu Lab avec buse de 0,4 mm) :

1. Importer le STL tel quel : il est déjà posé sur son méplat. Ne pas le faire pivoter.
2. Faire 5 copies, par exemple avec un clic droit puis « Cloner ».
3. Choisir le PETG, préférable au PLA pour sa tenue à l'humidité et à la chaleur des panneaux, comme pour V1. Couches de 0,20 mm, 4 parois et remplissage de 100 % : la pièce est petite, autant la faire pleine.
4. Aucun support ni bordure n'est nécessaire.

Essayer une goupille dans un trou avant d'imprimer les autres. Le diamètre réel d'un trou percé dans le bois varie selon le foret et l'essence : si la goupille force, réduire `PIN_D` de 0,1 ou 0,2 mm ; si elle a trop de jeu, l'augmenter, puis relancer le script.

## Clips des panneaux imprimés

L'adhésif double face lâche à la chaleur des panneaux. Chaque coin de panneau est donc tenu par un petit clip en C, sans vis ni colle, imprimé à partir de [`STL/clip_panneau.stl`](STL/clip_panneau.stl). Imprimer 16 clips, un par coin, plus 2 de rechange. Ils sont tous identiques.

![Clip à plat, clips en place vus de dessus et de dessous, et coupe d'un clip sur la barre et le panneau](CAD/images/cadre_clips.png)

Le bout de chaque panneau arrive au ras de la face extérieure de la barre. Le clip se glisse depuis l'extérieur sur ce bout de barre :

- son **bras haut**, de 17 mm et 2,5 mm d'épaisseur, passe sur le dessus de la barre ;
- son **dos**, de 3,5 mm, plus raide, descend le long de la face extérieure de la barre et arrête le bout du panneau ;
- son **bras bas**, de 6 mm, passe sous le coin du panneau, côté LED, sur 14 mm de large.

L'ouverture fait 19,8 mm pour 21 mm de barre et de panneau empilés : en s'écartant de 1,2 mm, le bras haut pince le panneau contre la barre. Le dos, plus épais que le bras, ne s'ouvre presque pas : c'est le bras haut, long, qui fait ressort. Les bouts des bras sont chanfreinés pour entrer facilement.

Le clip se pose au ras du bord du panneau, à chaque coin. Seule exception, au coin extérieur arrière droit : poser le clip à 40 mm du coin, dans l'axe du panneau. À la position la plus basse du cadre lumière, le clip passe ainsi à côté de la plaque du support du boîtier, qui arrive à la hauteur de la barre.

Les clips dépassent de 3,5 mm à l'avant et à l'arrière, et de 2,5 mm sur le dessus des barres. Au plus haut, ils restent 7,5 mm sous la ceinture haute.

Encombrement : 20,5 × 24,3 × 14 mm, environ 2,5 g de PETG par clip, soit 45 g pour 18 clips.

Avant de poser les clips, retirer l'ancien adhésif des barres et du dos des panneaux, au besoin avec de l'alcool isopropylique : un reste d'adhésif empêcherait le panneau de se plaquer contre la barre. La face LED remonte ainsi de 1 mm, l'épaisseur de l'adhésif.

Impression (Bambu Studio, Bambu Lab X1C, buse de 0,4 mm) : importer le STL tel quel, il est déjà à plat, profil en C sur le plateau. Les bras fléchissent ainsi dans le plan des couches et ne cassent pas à la pose. Cloner pour obtenir 18 clips. PETG, couches de 0,20 mm, 4 parois, remplissage de 100 %. Aucun support ni bordure.

Essayer un clip avant d'imprimer les autres : l'épaisseur réelle des tasseaux rabotés varie un peu. S'il ne serre pas assez, augmenter `CLIP_SQUEEZE` ; s'il entre trop difficilement, le diminuer, par pas de 0,2 mm, puis relancer le script. Si le bras bas masque des LED, réduire `CLIP_LIP`. Si les panneaux chauffent au point de ramollir le PETG, imprimer les clips en ASA.

## Boîtier de l'électronique

Le boîtier de V1 est debout au coin arrière droit de la structure, derrière le montant, posé sur la ceinture basse. Il se glisse par le haut dans un support imprimé, sans vis. Cet emplacement :

- est hors de l'emprise du bac (30 mm derrière son rebord) : l'eau qui coulerait du bac ne tombe pas dessus ;
- laisse libre l'avant, par où passe le réservoir, et les goupilles du montant arrière droit, dont les poignées passent 12 mm devant le support ;
- est proche du réservoir et de la pompe, et à mi-chemin des capteurs du bac et des panneaux LED.

![Boîtier de l'électronique : glissé dans son support au coin arrière droit, puis soulevé](CAD/images/cadre_detail_boitier.png)

Le boîtier est debout, sa longueur de 125 mm à la verticale, de 194 à 319 mm du sol : son dessus est 49 mm au-dessus du haut du bac. Son côté droit arrive au ras du côté droit de la structure, son fond est contre le support et son couvercle vers l'arrière. L'encoche des câbles se trouve dans la paroi du bas, près du couvercle : les câbles entrent par-dessous, et l'eau qui coulerait le long d'un câble ne peut pas entrer dans le boîtier.

### Support à glissière

![Support du boîtier, debout comme sur le plateau d'impression](CAD/images/cadre_support_boitier.png)

Le support, [`STL/support_boitier.stl`](STL/support_boitier.stl), est un U en PETG de 3 mm d'épaisseur, de 107 × 70 × 129 mm, qui enveloppe le boîtier sur trois côtés. Il est posé sur le dessus de la ceinture basse arrière (3) et vissé dans le dos du montant arrière droit :

- **une plaque** contre le dos du montant arrière droit, vissée dedans par deux vis à bois 4 × 25 mm, à 220 et 270 mm du sol, sous le trou de goupille le plus bas ;
- **deux joues** le long des côtés du boîtier, terminées par **des lèvres** de 5 mm qui passent devant les bords du couvercle et retiennent le boîtier vers l'arrière ;
- **un fond** posé sur le dessus de la ceinture basse arrière, sur lequel le boîtier repose. Il porte le poids du boîtier sur la ceinture, et peut y être vissé par deux vis à bois 4 × 25 mm, verticales, au milieu de l'épaisseur de la ceinture. Il ne fait que 33 mm de profondeur et laisse l'encoche des câbles libre ;
- **des fenêtres en losange** qui allègent la plaque, à gauche des vis du montant, et les joues.

Le boîtier a 0,5 mm de jeu de chaque côté dans la glissière. Il se glisse par le haut, et il en sort de la même façon pour ouvrir le couvercle : les lèvres empêchent de retirer le couvercle tant que le boîtier est en place.

Impression (Bambu Studio, buse de 0,4 mm) : importer le STL tel quel, il est déjà debout, posé sur son fond et le bas de ses parois. Toutes les parois sont verticales et les fenêtres en losange se ferment en pointe : aucun support n'est nécessaire. PETG, couches de 0,20 mm, 3 parois, remplissage de 25 %. Au plus 108 g de filament.

### Montage

1. Poser le support sur la ceinture basse arrière (3), au coin arrière droit, la plaque contre le dos du montant et la joue droite au ras du côté droit de la structure.
2. Le visser dans le montant avec deux vis à bois 4 × 25 mm, après des avant-trous, par les trous fraisés de la plaque.
3. Si on le souhaite, le visser aussi dans le dessus de la ceinture avec deux vis à bois 4 × 25 mm, par les trous fraisés du fond. Ces vis sont à au moins 28 mm des vis de la ceinture. Toutes les vis du support sont derrière le boîtier : on y accède en sortant le boîtier par le haut.
4. Installer l'électronique dans le boîtier, faire passer les câbles par l'encoche du bas, puis emboîter le couvercle.
5. Glisser le boîtier par le haut dans le support, couvercle vers l'arrière, jusqu'au fond.

## Arrosage

Le principe de V1 reste valable : la pompe du réservoir envoie l'eau dans le bac, et un trop-plein en renvoie l'excédent dans le réservoir.

- **Trop-plein** : percer le fond du bac au-dessus de la fente centrale du porte-bac, à 110 mm à gauche du milieu, et y monter le [passe-cloison imprimé du trop-plein](#passe-cloison-imprimé-du-trop-plein), avec un tube vertical dont la hauteur fixe le niveau d'eau. L'écrou du passe-cloison (30 mm au plus) loge dans la fente de 40 mm, et l'eau retombe directement dans le réservoir.
- **Arrivée d'eau** : le tuyau de la pompe monte par l'avant, passe sous le bac dans la fente centrale et se branche sur un [passe-cloison imprimé](#passe-cloison-imprimé-de-larrivée-deau), monté dans le fond du bac à 110 mm à droite du milieu, à l'autre bout de la fente.

Les positions du trop-plein et de l'arrivée d'eau se règlent avec `DRAIN_XY` et `INLET_XY` dans le script : ils doivent rester dans la fente et sous le fond du bac, et le trop-plein au-dessus du réservoir, ce que le script contrôle.

Comme dans V1, quand la pompe s'arrête, l'eau du bac redescend dans le réservoir par le tuyau et la pompe, qui ne font pas clapet : le bac se vide. Pour garder l'eau dans le bac entre deux arrosages, ajouter un clapet anti-retour pour tuyau de 6 mm sur le tuyau, sous le bac.

### Passe-cloison imprimé de l'arrivée d'eau

![Passe-cloison : pièces éclatées, et coupe une fois monté](CAD/images/passe_cloison.png)

Il amène l'eau de la pompe par le fond du bac et le rend étanche. Il est généré par [`CAD/passe_cloison.py`](CAD/passe_cloison.py), en trois pièces :

| Pièce | Fichier | Dimensions | Matière |
|---|---|---|---|
| Corps : collerette de Ø 30 côté eau, filet de Ø 15,5 au pas de 3, embout cannelé pour tuyau de 6 mm intérieur | [`STL/passe_cloison_corps.stl`](STL/passe_cloison_corps.stl) | Ø 30 × 34 mm, 6 g | PETG |
| Écrou six pans de 24 mm sur plats | [`STL/passe_cloison_ecrou.stl`](STL/passe_cloison_ecrou.stl) | 24 × 27,7 × 8 mm, 3 g | PETG |
| Joint plat, seulement sans joint torique | [`STL/passe_cloison_joint_tpu.stl`](STL/passe_cloison_joint_tpu.stl) | Ø 27 × 1,5 mm | TPU |

À acheter : un **joint torique de 18 × 3 mm** (diamètre intérieur × section), en NBR ou EPDM. Il se loge dans une gorge de 4,2 × 2,25 mm sous la collerette et s'y écrase de 25 % au serrage. Pour un autre diamètre intérieur, changer `ORING` dans le script : il doit rester entre le trou de Ø 16 et le bord de la collerette, ce que le script contrôle. À défaut, imprimer le joint plat en TPU et le poser sous la collerette.

L'étanchéité se fait côté eau, entre la collerette et le fond du bac : l'écrou, dessous, ne fait que serrer. Le filet a des flancs à 45° au lieu des 60° d'un filet métrique, pour s'imprimer sans support ; corps et écrou ne vont donc qu'ensemble. Le script vérifie que l'écrou se visse sans toucher le corps, avec 0,3 mm de jeu, et que le filet accepte un fond de bac jusqu'à 4,8 mm d'épaisseur avec le joint torique, 3,3 mm avec le joint plat. Sous le bac, l'embout descend à 28 mm sous le fond : il reste 42 mm au-dessus du réservoir pour courber le tuyau.

Impression (Bambu Studio, Bambu Lab X1C, buse de 0,4 mm), sans support ni bordure :

1. Importer les STL tels quels : le corps est déjà retourné, collerette sur le plateau et embout vers le haut ; l'écrou et le joint sont à plat.
2. Corps et écrou en PETG, couches de 0,16 mm pour un filet plus net, 5 parois et remplissage de 100 % : une pièce pleine ne laisse pas l'eau passer entre les couches.
3. Joint plat, si besoin, en TPU 95A, remplissage de 100 %.
4. Visser l'écrou à la main sur le corps avant de monter : il doit tourner sans forcer jusqu'à la collerette. S'il force, augmenter `CLEAR` de 0,1 mm ; s'il a trop de jeu, le diminuer, puis relancer le script.
5. Boucher le bout de l'embout du doigt et souffler par la collerette, ou remplir le corps d'eau : aucune fuite ne doit apparaître à travers les parois.

Montage :

1. Repérer, sur le fond du bac, l'axe de la fente centrale du porte-bac, à 110 mm à droite du milieu (côté opposé au trop-plein). Le fond doit y être plat sur un Ø de 30 mm au moins : décaler le trou le long de la fente s'il tombe sur une nervure.
2. Percer à Ø 16 mm au foret étagé, lentement et sans pression, le bac posé sur une cale en bois : un foret hélicoïdal fend le plastique. Ébavurer les deux faces au cutter.
3. Poser le joint torique dans la gorge de la collerette (une trace de vaseline le tient en place), ou le joint plat sous la collerette.
4. Passer le corps par le trou depuis l'intérieur du bac, puis visser l'écrou par-dessous. Serrer à la main, puis d'un quart de tour : trop serré, le fond du bac se déforme.
5. Remettre le bac sur le porte-bac : l'écrou et l'embout descendent dans la fente de 40 mm.
6. Enfoncer le tuyau sur l'embout jusqu'à la collerette ; le tremper quelques secondes dans l'eau chaude s'il force. Un collier de serrage par-dessus n'est pas nécessaire à la pression d'une petite pompe.
7. Remplir le bac d'eau, sans terreau, et vérifier qu'aucune goutte ne tombe sous le passe-cloison pendant une heure.

Si le tuyau n'a pas 6 mm de diamètre intérieur, le mesurer et changer `TUBE_ID` dans le script : l'embout et son passage d'eau s'y adaptent.

### Passe-cloison imprimé du trop-plein

![Passe-cloison du trop-plein : pièces éclatées, et coupe une fois monté](CAD/images/passe_cloison_trop_plein.png)

Il reprend la collerette, le filet, l'écrou et le joint de l'arrivée d'eau : on perce le même trou de Ø 16, et on achète un second joint torique de 18 × 3 mm. Seuls changent le corps et un tube vertical, générés par le même script :

| Pièce | Fichier | Dimensions | Matière |
|---|---|---|---|
| Corps : collerette et filet, passage de Ø 8 vers le réservoir, cône femelle de Ø 11 sur 10 mm de profondeur | [`STL/passe_cloison_trop_plein_corps.stl`](STL/passe_cloison_trop_plein_corps.stl) | Ø 30 × 18 mm, 4 g | PETG |
| Tube pour 15, 25 ou 35 mm d'eau | `STL/passe_cloison_trop_plein_tube_15mm.stl`, `_25mm.stl`, `_35mm.stl` | Ø 11 × 22, 32 ou 42 mm, 1,5 à 3 g | PETG |
| Écrou, et joint plat si besoin | Ceux de l'arrivée d'eau | | |

- **Niveau d'eau** : l'eau déborde par quatre créneaux de 3 × 3 mm au sommet du tube ; le bas des créneaux fixe le niveau, mesuré depuis le fond intérieur du bac. Si un godet ou une plaque coiffe le tube, l'eau passe encore par les créneaux.
- **Emboîtement conique** : le bas du tube est un cône mâle de 8 mm de long, qui perd 1 mm de diamètre sur cette longueur ; il entre dans le cône femelle du corps et le serre en s'y enfonçant, comme un raccord Luer. Sous quelques centimètres d'eau, ce contact suffit à rendre l'emboîtement étanche, sans joint. Le cône femelle garde 2 mm de réserve au fond : le tube serre toujours avant de buter, même si l'impression est un peu plus large ou plus étroite.
- **Changer de niveau** : retirer le tube en le tournant et en tirant, et en emboîter un autre, sans démonter le corps ni vider le bac.

Pour un autre niveau, changer `DRAIN_LEVELS` dans le script : le script refuse une hauteur qui dépasserait le haut du bac moins 15 mm, ou qui resterait au ras de la collerette.

Impression, en plus des réglages de l'arrivée d'eau : le corps se pose collerette sur le plateau, comme celui de l'arrivée ; le tube debout, cône en bas et créneaux en haut, sans support. Couches de 0,16 mm, 100 % de remplissage : la surface du cône fait l'étanchéité.

Montage :

1. Percer et monter le corps comme celui de l'arrivée d'eau (points 1 à 5), à 110 mm à gauche du milieu, dans l'axe de la fente.
2. Enfoncer le tube dans le cône en le tournant d'un quart de tour, fermement, sans forcer.
3. Remplir le bac au-dessus du sommet du tube : l'eau doit redescendre au bas des créneaux et s'y arrêter, sans que le niveau baisse ensuite. S'il baisse, une fuite passe par le cône ou par le joint : enfoncer davantage le tube, ou graisser légèrement le cône à la vaseline.

### Attache de tuyaux imprimée

Pour tenir côte à côte deux tuyaux souples de Ø 8 mm extérieur, imprimer [`STL/attache_tuyaux_8mm.stl`](STL/attache_tuyaux_8mm.stl), généré par [`CAD/attache_tuyaux.py`](CAD/attache_tuyaux.py). Ce sont deux pinces en C accolées, ouvertes du même côté, de 21 × 10 × 12 mm, environ 1,3 g de PETG :

- **pinces** alésées à Ø 7,8 mm : elles serrent un peu le tuyau pour que l'attache ne glisse pas le long ;
- **ouverture** de 6 mm : on y enfonce le tuyau, qui s'écrase pour passer puis reste tenu ;
- **entraxe** des tuyaux de 9,6 mm, avec une cloison de 1,8 mm entre eux.

En poser une tous les 15 à 20 cm le long des tuyaux.

Impression (Bambu Studio, Bambu Lab X1C, buse de 0,4 mm) : importer le STL tel quel, il est déjà à plat, profil en C sur le plateau. Les pinces fléchissent ainsi dans le plan des couches et ne cassent pas en clipsant. Faire autant de copies que nécessaire (clic droit, « Cloner »). PETG, couches de 0,20 mm, 4 parois, remplissage de 100 %. Aucun support ni bordure.

Si le tuyau entre trop difficilement, augmenter `OPENING` de 0,5 mm ; si l'attache glisse le long des tuyaux, réduire `GRIP_D` de 0,2 mm, puis relancer le script.

## Fichiers

| Fichier | Rôle |
|---|---|
| [`CAD/cadre_bois.py`](CAD/cadre_bois.py) | Script paramétrique : affiche la liste de débit, contrôle les jeux (réservoir, trop-plein, arrivée d'eau, panneaux, cadre lumière, goupilles) et écrit dans `STL/` la goupille, le clip des panneaux, le support du boîtier et les vues d'assemblage |
| [`CAD/rendu_cadre.py`](CAD/rendu_cadre.py) | Régénère les images de ce document dans `CAD/images/` |
| [`CAD/plan_pieces.py`](CAD/plan_pieces.py) | Régénère le plan coté des pièces : `CAD/images/cadre_pieces_cotes.png` et `plan_pieces_bois.pdf` |
| `STL/goupille_cadre_lumiere.stl` | Goupille à imprimer, déjà posée sur son méplat |
| `STL/clip_panneau.stl` | Clip d'un coin de panneau LED, à imprimer à plat |
| `STL/support_boitier.stl` | Support à glissière du boîtier de l'électronique à imprimer, déjà debout |
| [`CAD/passe_cloison.py`](CAD/passe_cloison.py), `STL/passe_cloison_*.stl` | Passe-cloisons de l'arrivée d'eau et du trop-plein : corps, tubes du trop-plein, écrou et joint plat, déjà posés dans leur sens d'impression |
| [`CAD/attache_tuyaux.py`](CAD/attache_tuyaux.py), `STL/attache_tuyaux_8mm.stl` | Attache qui tient côte à côte deux tuyaux souples de Ø 8 mm, à imprimer à plat |
| `STL/assemblage_v2_vue.stl`, `STL/assemblage_v2_eclate_vue.stl` | Vues d'assemblage, montée et éclatée, non destinées à l'impression |

```bash
pip install numpy trimesh manifold3d pyvista pillow matplotlib
```

```bash
python V2/CAD/cadre_bois.py && python V2/CAD/passe_cloison.py && python V2/CAD/rendu_cadre.py && python V2/CAD/plan_pieces.py
```

Principaux réglages, en tête de `cadre_bois.py` :

| Réglage | Valeur | Rôle |
|---|---|---|
| `TW`, `TL` | 20 × 40 mm | Section des tasseaux |
| `CLEAR_UNDER` | 150 mm | Hauteur libre sous la ceinture basse, pour le passage du réservoir |
| `DRAIN_GAP` | 40 mm | Fente entre les deux lattes du milieu du porte-bac |
| `BAC_CLEAR` | 10 / 5 mm | Jeu autour du rebord du bac : contre les montants en longueur, jusqu'aux lattes en largeur |
| `LEG_H` | 660 mm | Hauteur des montants |
| `FRAME_Z`, `HOLE_PITCH` | 280 à 550 mm, 30 mm | Positions du dessous des côtés du cadre lumière |
| `PANEL_GAP` | 8 mm | Écart entre deux panneaux |
| `CLIP_SQUEEZE`, `CLIP_LIP` | 1,2 mm, 6 mm | Serrage du clip sur la barre et le panneau, longueur du bras sous le panneau |
| `PIN_D`, `PIN_L` | Ø 7,7 mm, 38 mm | Diamètre et longueur sous la poignée de la goupille, pour des trous de Ø 8 (`HOLE_D`) |
| `DRAIN_XY`, `DRAIN_D` | (−110 ; 0), Ø 30 mm | Position et encombrement du passe-cloison du trop-plein |
| `INLET_XY` | (110 ; 0) | Position du passe-cloison de l'arrivée d'eau |

## Limites

- Les cotes du bac sont celles mesurées. Son épaisseur de paroi et la forme de son rebord sont supposées, sans effet sur le cadre.
- Le réservoir ne passe sous la ceinture basse avant qu'avec 10 mm de marge : un réservoir plus haut, ou posé sur un support, demande d'augmenter `CLEAR_UNDER`, ce qui rehausse toute la structure.
- Le fond du bac repose sur les lattes, sauf au droit de la fente centrale de 40 mm. Un fond très souple peut s'y creuser légèrement sous le poids du terreau mouillé : réduire `DRAIN_GAP` si nécessaire, sans descendre sous l'encombrement du passe-cloison.
- Les panneaux ne sont tenus qu'à leurs deux bouts, sur 288 mm de portée libre entre les clips.
- Au plus bas (trou à 300 mm), l'arrière du cadre lumière arrive au ras de la plaque du support du boîtier, sans jeu : le cadre se glisse par l'avant et vient en butée contre elle.
- Les passe-cloisons n'ont pas été imprimés ni essayés : le jeu du filet (`CLEAR`), le serrage de l'embout dans le tuyau (`TUBE_ID`) et l'étanchéité du cône du trop-plein sont à vérifier sur une première impression, avant de percer le bac. Si le cône fuit, essayer des couches plus fines, ou réduire `CONE_TAPER` pour un emboîtement plus long.
- Les clips n'ont pas été imprimés ni essayés. Le modèle suppose les coins des panneaux libres de LED sur 6 × 14 mm, et aucune fiche à leurs coins : vérifier sur un panneau. Leur serrage dépend de l'épaisseur réelle des barres (`CLIP_SQUEEZE`).
- Le support du boîtier n'a pas été imprimé ni essayé : le jeu de 0,5 mm par côté dans la glissière dépend de la précision de l'impression, du boîtier comme du support. Si le boîtier force, augmenter `BRK_CLEAR` dans le script ; s'il bouge trop, le diminuer.
