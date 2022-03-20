Dans le dossier où se trouve l'exécutable, il existe 2 sous-dossiers, `Art`, qui contient les ressources graphiques, et `level`, qui contient les différents fichiers de niveaux.

# anatomie d'un fichier de niveau
voici un exemple de fichier de niveau:
```json
{
    "$type": "monoDelta.Game.Model.Levels.Level, monoDelta",
    "StartTargetAmount": 1.0,
    "StartTargetZ": 10.0,
    "TargetSpawnDelay": 100,
    "TargetSpeed": -0.025,
    "BonusChance": 0.01,
    "PlayerLives": 3,
    "WinScore": 2500.0,
    "LevelName": "windmill",
    "Gravity": 0.0,
    "Wind": 0.05,
    "PossibleWeapons": [{
            "$type": "Game.Model.Weapons.Handgun, monoDelta",
            "lastFired": 0.0,
            "PowerLevel": 0,
            "Munitions": 0,
            "Spread": 100,
            "FireRate": 200
        },
        {
            "$type": "Game.Model.Weapons.Minigun, monoDelta",
            "lastFired": 0.0,
            "PowerLevel": 0,
            "Munitions": 0,
            "Spread": 100,
            "FireRate": 50
        },
        {
            "$type": "Game.Model.Weapons.Carabine, monoDelta",
            "lastFired": 0.0,
            "PowerLevel": 0,
            "Munitions": 0,
            "Spread": 100,
            "FireRate": 100
        },
        {
            "$type": "Game.Model.Weapons.Shotgun, monoDelta",
            "lastFired": 0.0,
            "PowerLevel": 0,
            "Munitions": 0,
            "Spread": 200,
            "FireRate": 200
        }
    ],
    "StartingGunIndex": 0
}
```

Ce fichier permet d'éditer le niveau comme l'utilisateur le souhaite, et cela en deux parties:

## partie 1: les variables de jeu

```json
    "StartTargetAmount": 1.0,
    "StartTargetZ": 10.0,
    "TargetSpawnDelay": 100,
    "TargetSpeed": -0.025,
    "BonusChance": 0.01,
    "PlayerLives": 3,
    "WinScore": 2500.0,
    "LevelName": "windmill",
    "Gravity": 0.0,
    "Wind": 0.05,
```

les variables suivantes sont celles qui sont sensée être modifiées par un utilisateur, voici leur rôle:

- `StartTargetAmount` définit le nombre de cibles qui seront générées au début du niveau (allant de `0` à `max_int`)
- `StartTargetZ` définit la distance à laquelle les cibles apparaîtront initialement (rappel, la distance minimal avant qu'une cible disparaisse et fasse des dégâts au joueur est de `3` (allant de `0` à `max_int`)
- `TargetSpawnDelay` définit le délai entre chaque apparition de cible (allant de `0` à `max_int`)
- `TargetSpeed` donne la vitesse à laquelle les cibles se rapprochent du joueur (si nombre négatif) ou... s'éloignent? (nombre positif)
- `BonusChance` donne la chance de faire apparaître un bonus au lieu d'une cible (allant de `0` à `1`)
- `PlayerLives` donne le nombre de vies que le joueur a au début du niveau
- `WinScore` donne le score à partir duquel le jeu considère que le joueur a gagné
- `LevelName` donne le nom qui sera affiché en jeu pour ce niveau, il est conseillé de mettre le même nom sur le fichier json pour simplifier les choses mais ce n'est pas strictement requis.
- `Gravity` donne la déviation d'accélération sur l'axe X (négative ou positive) (c'est très similaire à du vent dans son comportement)
- `Wind` donne la déviation d'accélération sur l'axe Y (- ou +), comme de la gravité
- `PossibleWeapons` est la liste d'armes que ce niveau connaît
- `StartingGunIndex` donne la position de l'arme dans la liste qui sera donnée au joueur au début de la partie

## partie 2 - les armes

Comme tout bon jeu de tir les armes ont un grand impact sur la partie, voici une arme type (dans la liste d'armes `PossibleWeapons`)

```json
"$type": "Game.Model.Weapons.Minigun, monoDelta",
"lastFired": 0.0,
"PowerLevel": 0,
"Munitions": 0,
"Spread": 100,
"FireRate": 50
```

tout ici peut être modifié pour changer le comportement de l'arme. Vous pouvez même changer son type.
dans l'espace de noms `Game.Model.Weapons.` les types `Carabine`,`Gun`,`Minigun` et `Handgun` ont tous le même comportement, seules leurs valeurs par défaut changent qui seront réécrites par ce fichier de toute manière. le type `Gun` ne doit **jamais** être utilisé car il est abstrait. Le type `Shotgun` en revanche va tirer plusieurs projectiles à la fois.

- `lastFired` n'a pas d'importance, c'est un compteur pour donner un cooldown aux tirs (inutile sauf si vous voulez bloquer l'arme au début en mettant un nombre négatif [millisecondes])
- `PowerLevel` est également inutile au joueur car il est utilisé dans des cas particuliers pour les armes par défaut.
- `Munitions`, idem, c'est un cas particulier peu ou pas intéressant, les armes de ce jeu n'ont pas de munitions.

- `Spread` est intéressant, il représente la déviation maximale en X et en Y que l'arme peut avoir quand elle tire un projectile (ce sera randomisé à moins de <`Spread`> distance de la crosshair) (chiffre entier sans virgule)
- `FireRate` est aussi intéressant car il change le délai de tir de l'arme. un délai plus court fera tirer l'arme plus vite (en millisecondes, sans chiffre à virgule)
