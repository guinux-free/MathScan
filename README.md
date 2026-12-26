<p align="center"><img src="images/icone.png" width="96" alt=""></p>

<h1 align="center">MathScan</h1>

<p align="center">Le sujet d'un contrôle de maths, scanné puis recopié dans MathPlume.</p>

MathScan accompagne [MathPlume](https://github.com/guinux-free/MathPlume), le cahier de maths au clavier. Il scanne la
feuille d'un sujet de maths, la fait lire par Claude, l'intelligence artificielle d'Anthropic, puis ouvre dans MathPlume
un document qui reprend le sujet : le texte, les formules, les tableaux et les figures. L'élève répond ensuite
directement sous les questions, sans avoir à recopier l'énoncé.

![MathScan : un sujet fait d'une image, d'un PDF et d'une feuille scannée, en cours de lecture](images/mathscan.png)

> **Préversion.** MathScan est encore jeune. Essayez-le à la maison avant de vous en servir en classe.

## Ce que fait MathScan

- **Un clic par feuille**, avec un scanner Brother DS-640 ou DS-940DW. Le DS-940DW lit le recto et le verso d'un seul
  passage ; avec le DS-640, on retourne la feuille. Les versos blancs sont ignorés.
- **Ou sans scanner** : une capture d'écran collée (Ctrl+V), une image PNG ou JPG, ou le PDF du sujet (10 pages au
  plus), ouverts ou glissés dans la fenêtre. Une photo prise au téléphone n'est pas prévue : MathScan ne la redresse
  pas.
- **Chaque page est lue pendant qu'on scanne la suivante.** À « Terminer », MathPlume s'ouvre sur le sujet, en
  général en moins de 30 secondes.
- **Une copie fidèle, rien de plus** : MathScan recopie le sujet ; il ne le résout pas, ne le corrige pas et ne le
  commente pas.
- **Les tests d'automatismes sans leur tableau** : une case à cocher met les exercices l'un sous l'autre, séparés par un
  trait, au lieu d'un tableau dont il faudrait remplir les cases.
- **L'écriture à la main, si on veut** : une case à cocher recopie aussi ce que le professeur a ajouté à la main sur la
  feuille. Elle est pour une feuille vierge : des réponses déjà écrites seraient recopiées aussi.
- **Un simple scanner aussi** : l'onglet « Scan en PDF » enregistre les feuilles en couleurs dans un PDF, sans Internet,
  sans clé et sans passer par MathPlume.
- **Rien de caché** : quand Claude n'est pas sûr de sa lecture, MathPlume montre le passage en jaune fluo et dit pourquoi
  (« 3 ou 5 ? »), pour le comparer à la feuille.
- **Ouvrir en images** : à tout moment, et même sans Internet, MathPlume peut s'ouvrir sur les images des pages,
  pour travailler à partir d'elles.

## Scanners pris en charge

| Scanner | Ce qu'il fait |
| --- | --- |
| Brother DS-940DW | recto et verso d'un seul passage |
| Brother DS-640 | une face à la fois : on retourne la feuille pour le verso |

- Seuls ces deux modèles sont reconnus, avec le pilote Windows de Brother. Ils ont été essayés branchés en USB ; le
  DS-940DW en Wi-Fi n'a pas été essayé.
- Les autres scanners, et les imprimantes qui savent scanner, ne sont pas pris en charge : MathScan ne les voit pas.
  Avec eux, scannez le sujet en PDF ou en image avec leur propre logiciel, puis ouvrez ce fichier dans MathScan.

## Ce qu'il faut savoir avant

- **MathPlume** 0.1.59 ou plus récent doit être installé : c'est lui qui ouvre le sujet.
- **Internet est nécessaire.** Contrairement à MathPlume, MathScan se connecte à Internet, mais seulement à l'API
  Claude d'Anthropic, pour faire lire les pages. Il n'y a ni compte MathScan, ni publicité, ni statistiques.
- **Il faut une clé API Claude personnelle, payante.** On la crée dans la [Console Claude](https://platform.claude.com/),
  on y achète des crédits, et l'on peut y fixer un plafond de dépense. La lecture coûte environ 0,10 $ par page,
  facturés par Anthropic sur ce compte. La clé se saisit une fois, dans les Réglages de MathScan ; Windows la garde
  chiffrée pour le compte de l'utilisateur. Sans clé, MathScan scanne quand même et ouvre les pages en images.
- **Les images des pages sont envoyées à Anthropic**, qui les traite selon ses propres conditions
  ([conditions commerciales](https://www.anthropic.com/legal/commercial-terms),
  [confidentialité](https://www.anthropic.com/legal/privacy)). N'y faites passer que des sujets, aucun document
  personnel.

## En contrôle

Avant d'utiliser MathScan pour un contrôle, **demandez l'accord du professeur** et de l'établissement. **Relisez
toujours le document en le comparant à la feuille** : une lecture automatique peut se tromper, même là où rien n'est
marqué. Aux examens où l'ordinateur doit rester hors connexion, comme le brevet, MathScan ne peut pas servir ;
MathPlume, lui, fonctionne sans Internet.

## Installer

1. Installez d'abord [MathPlume](https://github.com/guinux-free/MathPlume), 0.1.59 ou plus récent.
2. Pour scanner : installez le pilote Windows du scanner, depuis le site de Brother, et branchez le scanner en USB.
3. Téléchargez le fichier `MathScan-…-Setup.exe` de la dernière version, dans la page [Releases](../../releases)
   (à droite sur GitHub), et lancez-le. L'installation se fait dans le compte de l'utilisateur, sans droits
   d'administrateur ; MathScan s'ouvre, avec un raccourci sur le bureau et dans le menu Démarrer.
4. Ouvrez les **Réglages** de MathScan et collez-y votre clé API.

Il faut Windows 11, en 64 bits (Windows 10 n'a pas été essayé).

**Windows affiche « Windows a protégé votre ordinateur » ?** Le programme n'est pas signé par un certificat payant :
cliquez sur « Informations complémentaires », puis « Exécuter quand même ». Si Windows refuse sans proposer ce bouton,
c'est que le contrôle intelligent des applications (Smart App Control) est actif sur l'ordinateur : il bloque tout
programme non signé.

**Mettre à jour** : téléchargez et lancez l'installeur de la nouvelle version. Si le format des documents a changé,
mettez d'abord MathPlume à jour.

**Désinstaller** : Paramètres de Windows › Applications › MathScan. La clé chiffrée, le journal et les pages scannées
restent dans le dossier `%LocalAppData%\MathPlume.Donnees\MathScan` : supprimez-le pour les effacer.

## Conditions

MathScan est **mis à disposition gratuitement**, tel quel. **Nous déclinons toute responsabilité** quant à son
utilisation et aux problèmes qui pourraient être rencontrés avec le programme (erreur de lecture, frais d'API, perte
de travail, note…). Voir [LICENCE.md](LICENCE.md).

MathScan n'est ni édité ni approuvé par Anthropic ; Claude est une marque d'Anthropic. MathScan s'appuie sur des
logiciels et des polices libres (la bibliothèque Anthropic pour .NET, Avalonia, SkiaSharp, CSharpMath, la police Latin
Modern Math…) et sur la projection .NET du SDK Windows : leurs licences sont reproduites dans
[AVIS-TIERS.txt](AVIS-TIERS.txt), également installé avec le programme.
