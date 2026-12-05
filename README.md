<p align="center"><img src="banner.svg" alt="PDF Studio : lire, modifier, signer et assembler des PDF, hors ligne" width="100%"></p>

# PDF Studio

Outil PDF **gratuit et hors ligne** : lire, remplir, signer, caviarder,
fusionner, diviser, convertir, compresser et protéger vos documents, sans les
envoyer sur Internet.

> Windows 64 bits (installateur ou version portable)
> Gratuit pour un usage personnel, pédagogique et professionnel courant —
> voir [LICENCE.md](LICENCE.md)

## Télécharger

Dans la section **Releases** de ce dépôt, choisissez la dernière version
publiée puis l'un des deux fichiers :

| Fichier | Pour qui |
|---|---|
| **`PDF-Studio-Installation-<version>.exe`** | Installation sur votre poste ; PDF Studio peut devenir l'application PDF par défaut |
| **`PDF-Studio-Portable-<version>.exe`** | Rien à installer : à lancer depuis le Bureau ou une clé USB |

Les nouveautés de chaque version sont listées dans le [CHANGELOG](CHANGELOG.md).

## Démarrer

1. Lancez le fichier téléchargé (avec l'installateur, suivez l'assistant).
2. Ouvrez **PDF Studio**.
3. Déposez un document sur l'accueil : les actions possibles vous sont
   proposées.

Pour ouvrir vos PDF par défaut avec PDF Studio (version installée) :
**Paramètres → Applications → Applications par défaut** de Windows.

### Avertissement Windows au premier lancement

L'application n'est pas signée numériquement. Windows peut afficher
*« Windows a protégé votre ordinateur »* :

1. cliquez sur **Informations complémentaires** ;
2. puis sur **Exécuter quand même**.

Sur un poste d'entreprise ou d'établissement, un antivirus ou une politique de
sécurité peut bloquer ce type de fichier : contactez alors votre
administrateur.

## Fonctionnalités

### Lire

- Défilement continu, onglets, vignettes et sommaire, liens cliquables.
- Recherche, sélection et copie du texte, impression.
- Zoom, deux pages côte à côte, mode lecture et plein écran.
- Fichiers récents et reprise à la dernière page lue.
- Ouverture des PDF protégés par mot de passe.
- **Reconnaissance de texte (OCR)** des documents scannés, en français et en
  anglais.

### Modifier et signer

- Texte, date, coches et croix, formes, flèches, crayon, surlignage, images.
- Signature et paraphe : dessinés, saisis ou importés.
- Remplissage des formulaires.
- **Caviardage** : suppression définitive du contenu dans une copie.

### À signer (application de bureau)

- Ajoutez les dossiers à suivre, locaux ou partagés ; les sous-dossiers ne sont
  pas parcourus. Le menu indique le nombre de PDF en attente.
- Les dossiers sont vérifiés à l'ouverture et sur demande. Un rappel
  hebdomadaire (jour et heure réglables) s'affiche si PDF Studio est ouvert, ou
  à l'ouverture suivante.
- Signez, enregistrez, puis choisissez où ranger le document. Rien n'est
  déplacé ni écrasé sans votre accord.

### Transformer

- **Fusionner** des PDF et des images, en ordonnant les pages.
- **Diviser** par plages, par lots, page par page ou à la sélection.
- **Faire pivoter** une page, une sélection ou tout le document.
- **Convertir en PDF** : Word (`.docx`), Excel (`.xlsx`, `.xlsm`), CSV,
  images, texte, Markdown, HTML.
- **PDF en images** : JPG ou PNG.
- **Compresser** selon trois niveaux.
- **Protéger** par mot de passe (AES 256 bits), avec restrictions facultatives.
- **Numéros de page et filigrane**, avec aperçu.

Thèmes clair et sombre.

## Vos données

- Les documents sont traités **sur votre poste** : rien n'est envoyé sur
  Internet, aucun compte, aucun traceur.
- Les liens contenus dans un PDF s'ouvrent dans votre navigateur, si vous
  cliquez dessus.
- L'application conserve dans votre profil Windows la liste des fichiers
  récents, la dernière page lue, vos préférences d'affichage et les
  **signatures que vous choisissez de mémoriser**. Sur un poste partagé, ne
  mémorisez pas votre signature.
- Pour la fonction « À signer », s'ajoutent la liste des dossiers suivis, le
  dernier dossier de rangement, les réglages du rappel et le nom des fichiers
  signés encore présents dans ces dossiers.

## Limites connues

- La signature apposée est une **image** : ce n'est pas une signature
  électronique avancée ou qualifiée.
- Modifier un PDF déjà signé avec un certificat peut **invalider sa
  signature**.
- Le caviardage ne supprime que les zones que vous tracez. Les pages
  concernées deviennent des images ; signets, métadonnées, pièces jointes,
  champs et liens internes sont retirés. **Relisez la copie avant de
  l'envoyer.**
- L'outil **Masquer** recouvre sans effacer : pour des données
  confidentielles, utilisez **Caviarder**.
- La conversion de documents Word et Excel peut différer de Microsoft Office.
  Les graphiques et images des classeurs ne sont pas repris. Les formats
  `.doc`, `.xls`, `.pptx` et `.odt` ne sont pas pris en charge.
- La compression agit surtout sur les images : un PDF composé de texte gagne
  peu.
- Les restrictions d'un PDF protégé (impression, copie…) sont ignorées par
  certains logiciels. Un mot de passe oublié ne peut pas être retrouvé.
- Pas de conversion d'un PDF vers Word ou Excel.
- « À signer » : un document est reconnu comme signé uniquement sur le poste
  qui l'a signé. Remplacer l'original supprime la version non signée.

## Questions fréquentes

**L'application ne se lance pas.**
Vérifiez que Windows ne bloque pas le fichier : clic droit sur le `.exe` →
*Propriétés* → cochez **Débloquer** si la case est présente.

**Je ne peux pas rechercher de texte dans mon document.**
Il s'agit sans doute d'un scan : utilisez **Reconnaître le texte**, puis
enregistrez.

**Mon fichier d'origine est-il modifié ?**
Seul **Enregistrer** dans l'éditeur peut le remplacer, après confirmation ;
**Enregistrer sous**, avec un autre nom, le conserve. Un document protégé ou caviardé n'est jamais
écrasé par cette commande.

**Puis-je en donner une copie à un collègue ou à un camarade ?**
Non : la redistribution n'est pas autorisée sans accord de l'auteur. Indiquez
plutôt l'adresse de téléchargement. Voir [LICENCE.md](LICENCE.md).

## Licence

© 2026 Mickaël MURMANN. Tous droits réservés sur PDF Studio. Les composants
tiers sont soumis à leurs propres licences. Détails dans
[LICENCE.md](LICENCE.md) ; leurs textes sont réunis dans
[LICENCES-TIERCES.md](LICENCES-TIERCES.md).

L'application est fournie sans garantie : conservez vos originaux.

## Contact

Mickaël MURMANN — Le Lab de la forge
