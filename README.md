# Aulos, clavier antique

Un clavier de deux octaves dans le navigateur : 19 instruments anciens (flûte de Pan, aulos, oud, cithare, cornu…), 15 instruments synthétiques et 8 percussions.
On joue, on enregistre en pistes superposées et on repart avec un fichier MIDI ou une boucle WAV.

Tout tient dans `index.html`. Les sons sont calculés par la page : aucun échantillon, aucune bibliothèque, aucune connexion nécessaire.

Créé avec Claude Code Opus 5.6 le 28/12/2026

Accès au site : https://catonlaubergiste.github.io/aulos/

## Jouer

| | |
|---|---|
| Souris ou doigts | plusieurs doigts à la fois ; plus on touche vers le bas de la touche, plus la note est forte |
| Clavier AZERTY, octave grave | `W X C V B N ,` pour les blanches, `S D G H J` pour les noires |
| Clavier AZERTY, octave aiguë | `A Z E R T Y U I` pour les blanches, `é " ( - è` pour les noires |
| Percussions | pavé numérique 1 à 8 |
| Lecture | barre d'espace |
| Clavier MIDI | bouton « Brancher un clavier MIDI » (Chrome ou Edge) |

Certains claviers d'ordinateur bloquent des combinaisons de trois ou quatre touches.
Le menu « Une touche joue » donne alors des accords de 3 ou 4 notes avec une seule touche.

## Enregistrer

1. Régler le tempo et la durée, puis cliquer sur **Enregistrer** : quatre temps de décompte.
2. Jouer. La prise devient une piste et tourne en boucle.
3. Enregistrer de nouveau pour ajouter une piste par-dessus.
4. **Télécharger en MIDI** : un fichier à plusieurs pistes, percussions sur le canal 10.

« Effacer la dernière prise » retire le dernier enregistrement ; « Annuler » le rétablit.
Le métronome fonctionne aussi seul, sans enregistrer. L'instrument d'une piste peut être changé après coup.

« Caler sur » remet les notes en rythme.
La durée se choisit en mesures (jusqu'à 18) ou en tours complets du rythme antique, pour que la prise retombe avec lui.

## Écrire de la musique ancienne

- **Gamme** : modes grecs, modes médiévaux, gammes d'Orient et gammes de cinq notes. Les touches hors gamme sont grisées, la tonique est cerclée. On peut aussi bloquer les touches grisées.
- Les modes grecs et médiévaux portent les mêmes noms pour des gammes différentes : le dorien grec va de mi à mi, le dorien médiéval de ré à ré.
- **Rythmes antiques** : des blocs (dactyle, spondée, iambe, hexamètre, coup, silence, roulement…) à ranger sur deux lignes qui jouent ensemble. On les ajoute avec les boutons, on les déplace en les glissant, on les modifie en cliquant dessus.
- La ligne la plus courte se répète sous la plus longue : un « coup » et un « silence » sur la ligne 2 soulignent un dactyle sur deux de la ligne 1.
- Une longue vaut deux brèves. Coup, silence, relance et roulement durent autant qu'un dactyle.

## Composer un morceau

L'onglet **Composer** invente un morceau à partir d'une ambiance, d'un mode et d'un rythme antique.

- La mesure suit le pied choisi : trois temps pour l'iambe, cinq pour le crétique, trois mesures par vers pour l'hexamètre.
- Le morceau peut avoir une intro, un pont et une outro. Pour chacun, on choisit qui joue : rythme, basse, mélodie, ou leurs combinaisons. Le pont peut aussi être virtuose, tout en notes rapides. L'intro se joue une fois, puis la boucle tourne sans coupure ; « Terminer le morceau » enchaîne l'outro.
- La mélodie repose sur un motif d'une mesure, entendu deux fois de suite dès le début, puis repris tel quel, transposé ou légèrement orné, et ramené à la fin. Entre les reprises, des traits rapides montent, descendent ou font les deux. Il tourne autour d'une note-pôle : on l'amène, on la tient, on s'en éloigne, on y revient. « Autre mélodie » en invente une nouvelle sur le même accompagnement.
- En WAV : la boucle seule, le morceau entier, ou trois fichiers séparés (intro, boucle, outro) pour un jeu.
- « Mes blocs de rythme » reprend les blocs posés dans l'onglet Clavier.

Les pistes muettes ne sont pas exportées.

Le MIDI contient les notes, pas les sons : un autre logiciel les jouera avec ses propres instruments.
Pour garder les sons d'Aulos, par exemple dans Godot, utiliser le WAV : ses points de boucle sont reconnus à l'import.
« Télécharger pour Godot » donne un fichier à ouvrir dans l'extension Aulos de Godot.

## Bruitages

- **Pas de marche** : sol dur, graviers ou terre ; personne légère, moyenne ou lourde. Quatre pas, gauche et droite en alternance, en un fichier ou séparés.
- **Sons d'interface et d'action** : saut, sélection, validation, annulation, échec, réussite, pièce, choc.

## Origine des sons

Tous les sons sont calculés par la page (ondes, bruit filtré, cordes simulées, synthèse FM) : aucun enregistrement, aucune banque de sons, aucune bibliothèque extérieure. Aucune mélodie existante n'est enregistrée dans le programme.
