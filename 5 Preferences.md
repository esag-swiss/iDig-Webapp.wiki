## Configuration des projets avec preferences.json

### Le fichier preferences.json

Le fichier `preferences.json` définit la structure de votre projet archéologique. Ce fichier est automatiquement généré lors de l'installation de l'application iDig sur iPad et contient :

- **Nom du projet** : identifiant unique utilisé par le serveur
- **Structure des sondages** : définition des zones de fouille
- **Types d'items** : catégories d'objets à documenter
- **Champs personnalisés** : attributs spécifiques à votre projet

**Important :** Le nom du projet créé sur le serveur doit correspondre exactement au champ "project" défini dans le fichier `preferences.json` de l'application iPad.

### Exemples de configuration

Des exemples de fichiers `preferences.json` sont fournis avec l'installation de l'application iPad iDig. Ces exemples montrent comment configurer :

- Les types d'éléments (Feature, Context, Object, Lot, etc.)
- Les champs personnalisés

Pour plus d'informations sur la configuration, consultez : https://www.idig.tips/

### Structure du fichier `preferences.json`

Un exemple de base extrait de **PreferencesAGORA.json** :

```json
{
  "version": 2,
  "project": "Agora",
  "maxdigits": "6.3",
  "autonumber": true,
  "wgs84cpts": [
    /* 3+ points de contrôle WGS84/local */
  ],
  "fields": [
    {
      "field": "ArchiveNumber",
      "labels": { "el": "# Καταγραφής", "en": "Archive #" }
    },
    {
      "field": "Context",
      "labels": { "el": "στρωμ. ενότητα", "en": "context" },
      "valuelist": []
    },
    {
      "field": "Material",
      "labels": { "el": "υλικό", "en": "material" },
      "multivalue": true,
      "valuelist": [
        /* liste déroulante */
      ]
    }
    // ... autres champs
  ],
  "types": [
    {
      "type": "Context",
      "labels": { "en": "Basket" },
      "groups": [
        /* définition des groupes */
      ]
    },
    {
      "type": "Artifact",
      "labels": { "en": "Find" },
      "groups": [
        /* ... */
      ]
    }
    // ... autres types
  ]
}
```

#### Clés globales

- **version** : version des préférences.
- **project** : nom de votre projet (doit correspondre au serveur).
- **maxdigits** : contrôle le nombre de chiffres affichés autour de la virgule dans l’éditeur de polygones. maxdigits=6.3 signifie 6 chiffres au maximum avant la virgule et 3 chiffres après (s'applique uniquement à iDid app).
- **autonumber** : incrémente automatiquement les nouveaux identifiants, true par défaut (s'applique uniquement à iDid app).
- **wgs84cpts** : liste d’au moins trois points de contrôle pour convertir les coordonnées locales en WGS84.

#### Définition des types de documents (`types`)

Chaque `type` regroupe :

- **groups** : sections logiques d’affichage.
- **relations** : L’objet “relations” dans chaque “type” permet de définir les relations privilégiées qui proposés dans l’app directement en bas à droite de l’item par un signe +.
- **labels** / **plurals** : libellés singulier/pluriel par langue.

#### Définition des champs (`fields`)

Chaque entrée de `fields` décrit un attribut d’un document :

- **field** : nom interne du champ.
- **labels** : étiquettes affichées par langue (objet JSON). (Le format original déprécié des préférences utilisait uniquement les clés `label`/`plural` (qui n’acceptent qu’une seule chaîne). On vérifie d’abord la présence de `labels`, puis on revient sur `label`/`plural` si elles sont absentes, et enfin on utilise le nom du champ.)
- **valuelist** : liste de valeurs (vide pour dynamique).
- **multivalue** : autorise plusieurs sélections.
- **multiline** : champ sur plusieurs lignes.
- **multitype** : source diverse pour la liste de valeurs.
- **tips** : Conseils ou descriptions pour le champ.
- **number** : 'placeholder' n'est pas implémenté.
- **mandatory** : 'placeholder' n'est pas implémenté.
- **regexp** : 'placeholder' n'est pas implémenté.

#### Principaux champs

Le format utilisé par iDig pour les données repose sur Dublin Core.
Les 15 champs standard de Dublin Core (voir ci-dessous) ne doivent contenir que du texte lisible par l’humain.
Toutes les autres données exportées par iDig commenceront par un des préfixes Dublin Core (p. ex. DateEarliest).
Tous les champs personnalisés que vous créez doivent débuter par des préfixes différents.

Coverage : couverture spatiale ou temporelle de la ressource.
Type : nature ou genre de la ressource (définit le “type” de l’item).
Identifier : référence unique de l’élément.
Title : titre de l’élément (affiché dans la liste).
Creator : entité responsable de la création.
Date : date ou période liée à l’élément (générée automatiquement).
Description : résumé ou contenu de l’élément.
Relation : ressources liées (liste d’items associés).
Format : format, support ou dimensions.
Contributor : contributeur à la ressource.
Language : langue de la ressource.
Publisher : entité qui publie ou fournit.
Source : ressource d’origine (nom du document).
Subject : sujet ou thème traité.
Rights : informations sur les droits attachés.

#### Champs natifs iDig

Subtype: Permet de définir différentes propriétés pour le sous-type que celles définies pour le type
Identifier : utilisé par iDig pour affichage sur plan et sur le coté de la liste
Title : utilisé par iDig dans l’affichage de la liste
IdentifierUUID : identifiant unique universel
RightsSidelined : Permet de ne pas faire figurer les polygones ou points sur le plan
RightsLocked: Détermine si l'élément peut être édité ou non

RightsDeleted : est supprimé (utilisé par iDig app)
RightsTrashed : si l'élément est dans la corbeille de l'iPad ou non
RightsStatus : Utilisé pour colorer et filtrer les éléments par status ["Ready", "All Done", "Attention", "Will Process", "Waiting", "Open", "Closed", "Undefined","Will Catalog","Archived"]
Source : Secteur d'origine de l'élément, lorsque dupliqué d'un autre secteur.
RelationAttachments : seulement présent dans les items type image ou plan

#### Champs générés automatiquement

- CoverageXYZ: the 3D xyz data of the item as a WKT geometry collection
- CoverageGEO: the 2D geo data of the item as a WKT geometry collection (when wgs84cpts contains at least three WGS84 control points)
- CoverageUTC: a date or date range of the item's coverage (optional month, day, and time, negative years for BC dates)
- DateUTC: the date or date range of the item
- FormatImage: an image representation
- FormatImageTransformXYZ: the xyz affine transform for this item's image
- FormatImageTransformGEO: the geo affine transform for this item's image

##### Lors de l'ajout d'une relation

- RelationIsAboveUUID: { fr: "Sur", en: "is above" }
- RelationIsBelowUUID: { fr: "sous", en: "is below" }
- RelationIsNextToUUID: { fr: "à côté de", en: "is next to" }

- RelationIsAfterUUID: { fr: "postérieur à", en: "is after" }
- RelationIsBeforeUUID: { fr: "antérieur à", en: "is before" }
- RelationIsCoevalWithUUID: { fr: "contemporain de", en: "is coeval with" }

- RelationBelongsToUUID: { fr: "appartient à", en: "belongs to" }
- RelationIncludesUUID: { fr: "inclut", en: "includes" }

- RelationCutsUUID: { fr: "coupe", en: "cuts" }
- RelationIsCutByUUID: { fr: "coupé par", en: "is cut by" }

#### Champs facultatifs qui peuvent être générés

Exemples parmi d’autres :

Dates : CoverageEarliest, CoverageLatest, DateEarliest, DateLatest.
Données géométriques/mesures : CoverageAltitude, CoverageArea, CoverageEnvelope, CoveragePosition.
Informations d’image : FormatImageHeight, FormatImageWidth, FormatImageAnnotations.
Relations et pièces jointes : RelationAttachments, RelationURLs, RelationIsAbove, etc.
Droits et statut : RightsLocked, RightsSidelined, RightsTrashed, RightsStatus.
Références externes : SourceUUID, CoverageSpatialUUID, CoverageTemporalUUID, etc.

Chaque projet peut activer ou ignorer ces champs selon ses besoins.

# FAQ

Est-ce que les champs source et type doivent être indiqués dans préf ?
Si le nom du champ est explicite, est il nécessaire de mettre des labels ?
Les types “other” et “untyped” sont-ils indispensables?
Certains champs ont les propriétés “label”, “labels” et “plurals” Est ce que “label” est toujours utilisé par iDig ?
Quand c’est tous les “labels” sont vides “” quelle est la logique d’affichage ?
Les propriétés suivantes pour les fields “number” (the field value should be interpreted as a number), “mandatory” (a value should always exist in this field), "regexp” (a regular expression to check field validity).
On peut afficher une propriété “tips” pour le champ “type” mais est affiché ?
Est-ce que iDig reconnais un champ booléen "valuelist": [true, false], sinon pourrait intégrer cette précision ?
