# Conception mécanisme bielle-manivelle

Modèle 3D d’un mécanisme **bielle-manivelle** (ou système manivelle-bielle-piston), conçu en CAO et exporté au format STEP.

## Description

Ce projet modélise un mécanisme classique de conversion **rotation → translation linéaire** :

- la **manivelle** tourne autour d’un axe fixe ;
- la **bielle** transmet le mouvement à un **piston** ;
- le **rail** guide le piston en translation rectiligne.

Ce type de mécanisme se retrouve notamment dans les moteurs à combustion, les compresseurs ou les démonstrations pédagogiques en mécanique.

## Contenu du dépôt

| Fichier | Description |
|---------|-------------|
| `Conception mécanisme bielle manivelle.step` | Assemblage 3D complet au format STEP (ISO 10303-21) |

## Composants de l’assemblage

| Pièce | Rôle |
|-------|------|
| **Axe** | Arbre de rotation, support de la manivelle |
| **Manivelle** | Bras excentrique entraînant la bielle |
| **Bielle** | Biellette de liaison entre manivelle et piston |
| **Piston** | Élément mobile en translation |
| **Rail** | Guide linéaire du piston |

## Schéma fonctionnel

```
     Manivelle (rotation)
           │
           ▼
        Bielle (liaison)
           │
           ▼
   Piston ←── Rail (guidage linéaire)
```

## Ouvrir le modèle

Le fichier `.step` peut être ouvert avec la plupart des logiciels de CAO :

- **Autodesk Fusion 360** (logiciel source de la conception)
- FreeCAD
- SolidWorks
- Onshape
- CATIA, Inventor, etc.

> **Format :** STEP AP214 (`AUTOMOTIVE_DESIGN`)  
> **Dernière exportation :** 12 juin 2026

## Informations techniques

- **Logiciel d’origine :** Autodesk (Autodesk Translation Framework)
- **Unités :** millimètres (mm)
- **Type :** assemblage multi-corps avec 5 composants

## Utilisation

1. Téléchargez ou clonez ce dépôt.
2. Ouvrez `Conception mécanisme bielle manivelle.step` dans votre logiciel CAO.
3. Explorez l’assemblage, les contraintes et les composants individuels.
4. Exportez ou fabriquez les pièces selon vos besoins (impression 3D, usinage, simulation, etc.).

## Licence

Précisez ici la licence de votre choix (par exemple MIT, CC BY, usage personnel, etc.).
