# TP Data Visualization : Game of Thrones

Ce projet est une visualisation interactive des relations entre les personnages de la série Game of Thrones, réalisée à l'aide de la bibliothèque D3.js (v7). Il représente le réseau social sous forme de matrice d'adjacence.

 ## Fonctionnalités :

    Matrice d'Adjacence : Chaque carré représente une interaction entre deux personnages.

    Encodage Visuel :

        🟦/🟧 Couleur : Indique la Zone géographique (si deux personnages sont dans la même zone, la case prend la couleur de cette zone).

        Opacité : Indique l'Influence/Poids de la relation (plus le lien est fort, plus la case est opaque).

    Symétrie : La matrice est symétrique (les relations sont bidirectionnelles).

    Ré-ordonnancement Animé : Un menu déroulant permet de trier la matrice selon différents critères avec une animation fluide :

        Apparition (Ordre par défaut).

        Zones (Regroupe les familles et alliances).

        Influences (Trie par popularité).

## Comment lancer le projet :

    Avec VS Code (Recommandé)

    Installez l'extension Live Server.

    Faites un clic droit sur le fichier index.html.

    Choisissez "Open with Live Server".
