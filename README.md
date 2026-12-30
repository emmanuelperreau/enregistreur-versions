# Enregistreur : téléchargement

L'Enregistreur est une app de la barre des menus de macOS. Elle enregistre le son du Mac (vidéo, visio, appel) et le micro sur deux pistes, puis en écrit la transcription, sur le Mac.

Ce dépôt ne contient que les versions à installer. Il faut un Mac à puce Apple (M1 ou plus récent) sous macOS 26 ou plus récent.

## Installer

1. Télécharger le fichier `Enregistreur-<version>.dmg` de la [dernière version](../../releases/latest) et l'ouvrir.
2. Glisser « Enregistreur » sur le dossier « Applications ».
3. Ouvrir « Enregistreur » depuis Applications. macOS refuse la première fois : l'app n'est pas certifiée par Apple. Cliquer sur « Terminé » (pas sur « Placer dans la corbeille »).
4. Ouvrir Réglages Système › Confidentialité et sécurité, descendre jusqu'à « "Enregistreur" a été bloquée », cliquer sur « Ouvrir quand même », puis confirmer. C'est à faire une seule fois.
5. L'app apparaît dans la barre des menus : des guillemets « ». Elle demande où ranger les enregistrements, puis, au premier enregistrement, l'autorisation d'utiliser le micro et celle d'enregistrer le son du Mac.

Le mode d'emploi complet est dans le fichier « Lisez-moi » de l'image disque.

### Si une version plus ancienne était déjà installée

Si l'Enregistreur était déjà sur ce Mac avant la version 1.0.8 (ou compilé sur place), macOS garde ses anciennes autorisations et redemande sans fin celle d'enregistrer l'écran et le son, même si « Enregistreur » paraît activé dans les réglages. À faire une fois : quitter l'app, puis, dans le Terminal :

```bash
tccutil reset ScreenCapture fr.serviam.enregistreur
```
```bash
tccutil reset Microphone fr.serviam.enregistreur
```

Rouvrir l'app, cliquer sur les guillemets et accepter les deux demandes. Les mises à jour suivantes, proposées dans le menu, gardent les autorisations.

## Ce que l'app télécharge et envoie

- À son premier lancement, l'app télécharge chez NVIDIA l'outil qui distingue les voix d'une vidéo et son modèle (115 Mo, une fois). Rien n'est envoyé.
- À la première transcription d'une langue, macOS télécharge chez Apple le modèle de dictée de cette langue. Rien n'est envoyé.
- Une fois par jour, l'app lit dans ce dépôt quelle est la dernière version, et la propose dans son menu. Rien n'est envoyé, et rien n'est installé sans un clic.
- L'app n'envoie jamais le son. Si vous rangez les enregistrements dans un dossier synchronisé (iCloud Drive, Google Drive, Dropbox…), c'est ce service qui les copie en ligne, son compris.
- Le texte d'une transcription ne part chez Anthropic que par quatre options, que vous activez vous-même :
  - la synthèse par Claude, avec votre propre clé : la transcription entière ;
  - les suites des appels : la transcription entière de chaque appel, par Claude Code, s'il est sur votre Mac, qui n'a alors accès à rien d'autre. Le mail ou le rendez-vous préparé ne s'ouvre que sur votre clic ; pour un rendez-vous, son contenu part alors chez Google ;
  - l'extension « Enregistreur » de l'app Claude : ce que Claude lit quand vous le lui demandez (liste des enregistrements, transcriptions avec vos échanges avec @Claude) ;
  - les questions posées à @Claude pendant un enregistrement : la question, le texte entendu jusque-là et ce que Claude lit pour répondre. @Claude passe par Claude Code, s'il est sur votre Mac, et peut lire les fichiers du Mac, votre mémoire, les mails, l'agenda, les documents et WhatsApp par les connecteurs de votre compte Claude, et ce que vos réglages de Claude Code autorisent déjà.
- Si vous connectez un agenda Google dans le menu, l'app y lit les rendez-vous autour de l'heure de chaque enregistrement : seuls partent votre autorisation d'accès, en lecture seule, et cet horaire.

## Confidentialité

L'Enregistreur n'a ni serveur ni compte : ses auteurs ne reçoivent ni vos enregistrements, ni vos transcriptions, ni vos données.

- Les enregistrements et les transcriptions sont rangés dans le dossier que vous choisissez, et les réglages restent sur votre Mac. Ce qui peut en sortir est décrit ci-dessus, dans « Ce que l'app télécharge et envoie » ; l'app n'a pas d'autre sortie réseau.
- Agenda du Mac, Contacts et historique d'appels, si vous laissez l'app les lire : lus sur le Mac seulement, pour nommer la séance et, dans un appel à deux, l'autre voix, et pour bien écrire ces noms dans la transcription. Le nom retenu est écrit dans le nom du dossier et dans la transcription, le sujet tiré d'un rendez-vous dans le nom du dossier : ils peuvent partir si vous activez une des quatre options ci-dessus.
- Agenda Google, si vous connectez votre compte :
  - l'app demande seulement la lecture de vos agendas (`calendar.readonly`) et l'adresse du compte, qu'elle affiche dans son menu ;
  - les rendez-vous sont lus directement chez Google depuis votre Mac. Leur titre et leurs participants servent, sur le Mac, à nommer la séance et, dans un appel à deux, l'autre voix de la transcription, et à y bien écrire ces noms ;
  - l'app ne transmet le rendez-vous lui-même à personne ; le nom ou le sujet qui en est tiré peut partir chez Anthropic si vous activez la synthèse, les suites des appels, l'extension de l'app Claude ou @Claude ;
  - l'autorisation est gardée dans le trousseau du Mac : « Retirer ce compte », dans le menu, l'efface du Mac, et [myaccount.google.com/permissions](https://myaccount.google.com/permissions) la supprime chez Google ;
  - l'usage des données reçues des API Google respecte le [règlement sur les données utilisateur des services d'API Google](https://developers.google.com/terms/api-services-user-data-policy), y compris ses exigences d'usage limité.

## Enregistrer d'autres personnes

Selon le pays et le contexte, enregistrer quelqu'un sans le prévenir peut être interdit. Prévenir les personnes enregistrées relève de la seule responsabilité de l'utilisateur.

## Composants tiers

L'Enregistreur ne contient et ne redistribue aucun de ces composants : l'app de chaque utilisateur les télécharge chez leur éditeur.

- NeMo-Speech.cpp, de NVIDIA (licence Apache 2.0) : [github.com/NVIDIA/NeMo-Speech.cpp](https://github.com/NVIDIA/NeMo-Speech.cpp).
- Nemotron 3 Diarization, de NVIDIA (licence « OpenMDW License Agreement, version 1.1 », [texte](https://openmdw.ai/license/1-1/)) : [huggingface.co/nvidia/Nemotron-3-Diarization](https://huggingface.co/nvidia/Nemotron-3-Diarization).
