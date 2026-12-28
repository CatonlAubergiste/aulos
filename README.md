# Aulos, clavier antique

Un clavier de deux octaves dans le navigateur : 19 instruments anciens (flûte de Pan, aulos, oud, cithare, cornu…), 15 instruments synthétiques et 8 percussions.
On joue, on enregistre en pistes superposées et on repart avec un fichier MIDI ou une boucle WAV.

Tout tient dans `index.html`. Les sons sont calculés par la page : aucun échantillon, aucune bibliothèque, aucune connexion nécessaire.

Créé avec Claude Code Opus 5.6 le 28/12/2026

Site à lancer : https://catonlaubergiste.github.io/aulos/ 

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

## Écrire de la musique ancienne

- **Gamme** : modes grecs, modes médiévaux, gammes d'Orient et gammes de cinq notes. Les touches hors gamme sont grisées, la tonique est cerclée. On peut aussi bloquer les touches grisées.
- Les modes grecs et médiévaux portent les mêmes noms pour des gammes différentes : le dorien grec va de mi à mi, le dorien médiéval de ré à ré.
- **Rythme antique** : dactyle, spondée, iambe, hexamètre… joués par les percussions choisies pour les longues et les brèves. Une longue vaut deux brèves.
- **Composer** invente un accompagnement dans la gamme choisie et garde le rythme antique installé.

Les pistes muettes ne sont pas exportées.

Le MIDI contient les notes, pas les sons : un autre logiciel les jouera avec ses propres instruments.
Pour garder les sons d'Aulos, par exemple dans Godot, utiliser le WAV : ses points de boucle sont reconnus à l'import.
