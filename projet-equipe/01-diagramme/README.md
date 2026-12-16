# Diagramme du système — 26 nov (10 %)

> Remise par courriel à cc-philippe.vandal@etsmtl.ca et cc-Liane.Decary-Chen@etsmtl.ca

## Membres de l'équipe
- _[Nom 1]_
- _[Nom 2]_
- _[Nom 3]_

## Diagramme (flowchart)

Le diagramme montre le fonctionnement du projet, les interactions entre les composantes et la séquence des opérations, de l'entrée des données jusqu'aux résultats ou rétroactions.

Option A — image exportée (Figma, draw.io, Miro…) :

![Diagramme du système](images/diagramme.png)

Option B — diagramme Mermaid (GitHub l'affiche directement ; modifie-le à ta guise) :

```mermaid
flowchart TD
    A([Démarrage]) --> B[Lecture du capteur<br/><i>ex. capteur de distance</i>]
    B --> C{Valeur > seuil ?}
    C -- Oui --> D[Traitement<br/><i>ex. calcul, mappage</i>]
    C -- Non --> B
    D --> E[Sortie / actuation<br/><i>ex. DEL, moteur, son</i>]
    E --> F[/Rétroaction à l'utilisateur/]
    F --> B
```

## Texte de contextualisation (≈ 250 mots)

_[Décris l'intention du projet, son fonctionnement et aide à lire le diagramme : quelles sont les entrées, comment elles sont traitées, quelles sont les sorties et la rétroaction pour l'utilisateur.]_

<!-- Nombre de mots : ___ / 250 -->
