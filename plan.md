# Plan de la présentation — Bonnes pratiques pour travailler avec l'IA (SDLC)

> Premier jet déduit d'un retour d'expérience oral. À raffiner.
> Les trois parties et la clôture ont une première version dans `slides.html`. Les anciennes slides « À reprendre » sont retirées : leur contenu est repris ci-dessous, ou abandonné (voir « Écarté »).
> Repères : en haut à gauche, le fil d'Ariane des trois parties (L'équiper, L'onboarder, L'éduquer) montre où on en est.
> Style : le minimum de texte sur la slide, puisque l'orateur parle. Ce qu'il dit va dans les notes de la slide (`<aside class="notes">`), visibles par défaut en lecture sur ordinateur et mobile.

## Fil rouge

**L'IA est ton nouveau collègue : brillant, mais il arrive les mains vides.**
On lui parle comme à un humain, pas comme à un système informatique. On l'équipe, puis on l'onboarde sur ton projet. On l'éduque : chaque travers a sa parade.

**Une présentation à tiroirs** : chaque partie suffit à repartir avec quelque chose.

| Tiroir | Tu repars avec |
|---|---|
| 1. L'équiper | les bons outils, et ce que chacun permet |
| 2. L'onboarder | le cycle d'itération : tu travailles avec lui, une session et une PR à la fois, sur ta discovery. La promesse est tenue ici. |
| 3. L'éduquer | corriger le résultat et conserver les consignes pour les prochaines sessions |

Version courte : les tiroirs 1 et 2.

Ouverture : le collègue dit bonjour. Clôture : toute l'équipe de collègues dit bonjour.

## Public et promesse

Public : les Product Managers d'abord, et plus largement ceux qui ne sont pas pointus en tech. Ils utilisent déjà l'IA, mais pour poser des questions. Durée : environ 60 minutes, questions incluses.

Promesse : « À la fin, tu sauras lancer un projet qui exploite vraiment l'IA, sur ton sujet de discovery. »

En lecture, les notes tutoient comme les slides. N les masque ou les affiche. En salle, P masque les commandes et les notes, et rétablit les étapes au clic. P ramène à la lecture. F commande le plein écran indépendamment du mode. Le sommaire reprend les sujets marqués par `data-topic` dans les slides et suit leur numérotation. « Copier le lien » partage la slide affichée.

Pas de méthode propre à un projet (PARA, ADR, YAGNI, Party Mode…) : on garde l'idée, sans le nom.

## Intro. Ton nouveau collègue

- Titre : « L'IA, ton nouveau collègue. Tu t'en sers déjà. Pas encore à pleine puissance. »
- Mains levées : qui a utilisé une IA cette semaine ? Pour autre chose que poser une question ? La salle constate l'écart elle-même.
- La promesse, seule sur sa slide, puis pourquoi maintenant : les devs ont pris le virage, le produit en est encore à la question-réponse.
- Le collègue dit bonjour : un nouveau collaborateur qui rejoint ton équipe (il servira l'entreprise une fois équipé), il est brillant, on lui parle comme à un humain (exemple avant/après d'une demande).
- Le collègue pensif : il arrive les mains vides, il faut l'équiper, l'onboarder et l'éduquer pour en tirer le meilleur.
- Les trois étapes en frise, une par une : équiper, onboarder, éduquer. Tu peux t'arrêter après chaque étape.

## 1. L'équiper

Message : l'équipement est générique, il sert dans tous les projets de l'entreprise. À la fin, tu as les bons outils et tu sais ce que chacun permet ; il connaît l'entreprise, pas encore ton projet.

Une slide par niveau : la solution, puis au clic ce qu'elle permet de faire en plus (étiquette jaune « Tu peux »). Le problème suit sur sa propre slide, sans titre : la mascotte embêtée en grand au centre (goutte de sueur, bulle vide, point d'interrogation, recettes qui volent), l'étiquette « Problème » et la phrase en dessous, la slide teintée de rouge. La slide suivante le résout. Les titres disent ce que le niveau apporte, pas l'objet dessiné. Les exemples sont annoncés (« Exemples de harnais »). À gauche de la mascotte, un inventaire vertical façon jeu vidéo : une case par objet (bulle de parole, télécommande, disquette, guide, casquette), qui se remplit slide après slide. Complet, un halo et des paillettes l'entourent. Le détail est dans les notes.

- LLM = « À la base, il n'a qu'une tête » : il ne sait que réfléchir, même pas mémoriser. L'usage le plus basique, ChatGPT ou Gemini sur le web. Tu peux : poser des questions, reformuler, trouver des idées. Pas de problème : on enchaîne sur le RAG.
- RAG = petite évolution, il lit tes documents avant de répondre (Gemini Notebook). Tu peux : interroger tes documents. Problème : ça reste une tête, il n'agit toujours pas.
- Harnais = un corps et une télécommande. Titre : « Ajoute-lui un corps : tu obtiens un agent » ; ce corps, c'est le harnais : Claude Code, Codex, GitHub Copilot. Au clic, tes outils remplacent la phrase et les exemples, et il pointe sa télécommande vers eux (Drive, Miro, Slack, Figma, GitHub, et tout le web via ton navigateur) : tu peux le faire agir dans tout ce à quoi tu as accès, si tu l'autorises. Problème : à chaque session il faut tout lui redire, et un autre collègue ne peut pas lui parler.
- Mémoire (disquette) = « Complète sa tête avec une mémoire » : il sait maintenant réfléchir et retenir. On enregistre des fichiers qu'il saura relire : sur ton ordinateur pour travailler seul, ou mieux, sur un dépôt GitHub, plus sûr et partagé avec l'équipe. Ce qu'on y écrit sur le projet relève de l'onboarding. Tu peux : faire du vibe coding. Problème : il improvise, même demande, résultat différent ; exemple : « Fais le compte rendu de la réunion » donne lundi la décision et les actions (qui, pour quand), jeudi un paragraphe creux, sans décision ni action.
- Guide (manuel), en deux slides comme LLM et RAG :
  - Skills = procédure écrite pour une tâche précise : synthétiser des entretiens, rédiger une user story, écrire un compte rendu. Tu peux : obtenir le même travail, bien fait, à chaque fois ; dans le même bloc, sans contour, l'analogie de la cuisine illustrée par la mascotte qui fait sauter une crêpe, ta recette à la main (sans recette : la première poêle venue et de l'huile ; avec la tienne : tes crêpes, au beurre salé). Problème : trop de recettes à gérer, il ne sait plus où donner de la tête (la mascotte débordée).
  - Framework de skills = petite évolution, les recettes rangées en une méthode : BMAD, Spec Kit, GSD. Tu peux : dérouler toute une démarche, de l'idée à la livraison. En notes : un cadre, pas une obligation (BMAD est lourd pour de la discovery) ; appeler le skill par son nom, sinon il improvise. Problème : il ne connaît rien de notre boîte.
- SDLC d'entreprise (casquette) = « Rends-le corporate avec la surcouche de ton entreprise » : surcharge le framework. Tu peux : livrer un travail que l'équipe reconnaît comme le sien. Pas d'exemple nommé : la présentation ne se fait pas qu'à un seul client.
- Récap : les cinq niveaux côte à côte, chacun avec ce qu'il permet de faire (poser des questions, agir dans tes outils, vibe coder, travailler avec méthode, livrer comme l'équipe).
- Transition : tu peux démarrer n'importe quel projet ; il ne connaît pas encore le tien, il faut l'onboarder.

## 2. L'onboarder : le cycle d'itération

Message : il est équipé, on l'onboarde en se mettant au travail avec lui. Le fil rouge est le cycle d'itération : une session, un objectif, une PR, puis une session neuve. À la fin, tu sais mener ta discovery avec lui, cycle après cycle.

Repère visuel : en haut à droite, la mini-carte du cycle, comme l'inventaire de la partie 1. Sept étapes reliées, une flèche de retour en dessous ; l'étape en cours est en jaune, les étapes faites en bleu. Le cycle complet apparaît en grand, en anneau autour de la mascotte, à l'ouverture et à la fin de la partie.

Pas de slide rouge dans cette partie : c'est le chemin nominal, avec ses bons gestes. Les problèmes sont dans la partie 3. Le vocabulaire des devs (session, commit, PR, merge) est gardé et vulgarisé. Exemple fil rouge : écrire le brief de la discovery sur la gestion des stocks.

- **Le cycle d'itération**, en anneau : ouvre une session, parle-lui de ton sujet, revois son plan, il exécute le plan, commit et PR, relis et commente, merge, puis session neuve.
- **1. Ouvre une session** (il dit bonjour) : une conversation avec lui, dans ton harnais. Dans l’exemple, il repart des fichiers du projet. Certains outils peuvent aussi retrouver des échanges précédents. La toute première fois, un dépôt par projet, et la surcouche de l'entreprise s'y installe. Une session, un objectif.
- **2. Parle-lui de ton sujet**, le plus précisément possible : il ne sait rien de ton métier tant que tu ne le lui donnes pas, ou ne lui dis pas où chercher. Documents, verbatims, comptes rendus, liens Miro et Drive ; en vocal, tu en dis plus, plus vite.
- **2 bis. Dis-lui ce qui fait foi** : sinon il met le cadrage de mars et l'atelier d'octobre au même niveau (context poisoning). Tu peux : « Retourne voir, ça a changé ».
- **3. Demande-lui un plan, et revois-le** : avant d'écrire, il dit quels fichiers il va créer et ce qu'il y mettra. C'est le moment le moins cher pour corriger.
- **4. Il exécute le plan** : brief, synthèses, PRD, avec les skills du framework, appelés par leur nom. Il écrit dans des fichiers du dépôt, pas dans la conversation.
- **5. Commit et PR** : « Commite et ouvre une PR. » Le commit est une sauvegarde datée, la PR une proposition de modification que tu relis avant de l'accepter. Ce qui n'est pas commité est perdu.
- **6. Relis et commente sur GitHub** : une maquette de PR (le fichier modifié, ton commentaire, sa réponse). Puis, dans ta session : « Prends en compte les commentaires de la PR. » Il corrige, nouveau commit, nouvelle relecture, jusqu'à satisfaction.
- **7. Merge** : la modification entre dans le dépôt, pour l'équipe et pour sa prochaine session. Tu peux : reprendre trois semaines plus tard, « Où en est-on ? ».
- **Puis, une session neuve** : la fenêtre de contexte comme un bureau de taille fixe, la compaction, le coût en tokens, le repère d'environ 25 % (une recommandation, pas une règle). Le dépôt se souvient : la session neuve relit ce qui est mergé.
- **Cycle après cycle** : l'anneau complet ; brief, synthèses, PRD, la discovery grandit une PR à la fois. Tu peux t'arrêter là.

## 3. L'éduquer : les problèmes que tu vas croiser

Message : cycle après cycle, ses travers reviennent. Corrige le résultat et conserve une consigne pour guider les prochaines sessions. Ce n'est pas le modèle qui apprend : l'outil recharge les consignes dans son contexte. Ça réduit les répétitions, sans supprimer la relecture.

D'abord une seule slide de constats, sans parade intercalée : les quatre travers s'empilent à gauche, un par clic ; à droite, la mascotte et l'exemple du travers en cours remplacent le précédent. Le format concerne la présentation de la réponse ; le périmètre concerne le travail ajouté sans demande. Puis la correction et la prévention, avec les fichiers de consignes. Pas de bloc « Usages » hors de la partie 1. Les autres slides sont fixes, sauf deux avant/après : la session de mardi, et les fichiers chargés avant le prompt.

- **Ses travers, par défaut** : format inadapté (du texte, quand tu attendais un tableau, un schéma, un exemple), périmètre dépassé (un résumé attendu, une PR de cinq fichiers), complaisance et vocabulaire. Des frictions simples, que chacun a vécues. Une illustration et un exemple par travers ; le détail reste dans les notes.
- **Dit dans la session, oublié à la suivante** : la pièce de session de la partie 2, deux fois. Lundi, tu demandes un schéma, il obéit ; au clic, mardi, session neuve, nouveau collègue : de nouveau un mur de texte. Corriger dans la conversation ne corrige pas son comportement ; il faut corriger à la source. AGENTS.md n'est pas encore nommé.
- **Solution : AGENTS.md** : un fichier relu par l'agent au début de chaque nouvelle session. La pièce de session, mercredi : AGENTS.md est collé au mur (« Des schémas plutôt que des longs discours »), le nouveau collègue rend un schéma. En notes : ce n'est pas le modèle qui apprend ; « retiens-le dans AGENTS.md », puis relire la consigne.
- **Avant ton prompt, il a déjà lu** : la fenêtre d'agent d'une session neuve. Au clic, au-dessus du prompt, les fichiers chargés en coulisse, sans leur contenu (détaillé ensuite) : ton AGENTS.md (tes préférences) et celui du projet (règles d'équipe). Le modèle (Claude Opus 5.5) est dans le sélecteur de la barre de saisie : son caractère de base, appris à l'entraînement, pas un fichier. La surcouche de l'entreprise n'y figure plus : c'est de l'outillage, pas une consigne que tu écris.
- **Ton AGENTS.md : tes préférences** : selon l'outil, AGENTS.md, CLAUDE.md, copilot-instructions.md. Dedans : ton, format, langue, façon de travailler (les parades aux trois premiers travers). Pas dedans : les règles d'un projet (elles déborderaient sur les autres) ni les procédures, qui sont des skills (relues partout, elles le contraindraient trop fort).
- **AGENTS.md du projet : les règles de l'équipe** : les règles générales propres au projet, accordées avec l'équipe : vocabulaire (parade au dernier travers), organisation, règles de travail (une transcription de réunion met à jour les questions ouvertes, jamais la présentation générale, tenue à la main). Dans le dépôt, versionné, modifié par PR.
- **Tout n'a pas à être dans AGENTS.md** : relu à chaque session, il reste court et renvoie vers d'autres fichiers selon la tâche (glossaire avant de rédiger, procédure pour une transcription, sources pour un chiffre). Exemple : une session « Synthétise les entretiens » n'ouvre que le glossaire. Un lien peut pointer vers un autre dépôt, pour l'agent des devs.

## Clôture

- **Bravo** : slide à fond jaune, comme les étapes ; le fil d'Ariane montre les trois étapes faites. Le collègue applaudit : « Ton IA est équipée, onboardée et bien éduquée. »
- **Pour aller plus loin** : six pistes en tuiles, puis « … » : les sous-agents, le bon modèle (intelligence, effort de réflexion), tes propres skills, de nouveaux outils (MCP), des sessions en parallèle, les automatisations (écho à la « ferme d'agents » de LinkedIn).
- **Formule d'une IA performante** : son efficacité dépend de l'agent et de la donnée. L'agent apporte l'intelligence ; la donnée, seul toi peux la fournir.
- **Un coût d'entrée, vite rattrapé** : la pièce de session de la partie 2, deux fois. Au premier projet, tu remplis le mur : sois concis, format de mes slides, contexte de l'équipe, sujet. Au projet suivant, les trois premiers post-its sont déjà là (AGENTS.md, skill, projet précédent) ; seul le sujet est neuf.
- **La priorité : la connaissance commune** : un mur partagé, toute l'équipe de collègues devant. Post-its : glossaire, décisions et leur pourquoi, discovery, skills de l'équipe, retours utilisateurs, et un « + » en pointillés. Ce que l'un écrit sert à toutes les sessions de tous ; plus le mur s'enrichit, plus l'IA est pertinente. Le modèle n'apprend pas de nous : ses réponses progressent par la connaissance qu'on lui apporte, écrite et partagée.
- **Mets les mains dedans** : une fois les bases en place, expérimente sur tes vrais sujets, jauge-le, forme-le à ta façon. Le considérer comme un collègue, c'est déjà avoir une partie des compétences pour le former : le relationnel, la pédagogie, comme avec un humain.
- **À toi de jouer** : toute l'équipe de collègues dit bonjour. L'équipe dit « Merci ! » dans une bulle ; dessous, « À toi de jouer. » et « Des questions ? » Les deux réflexes (pas un moteur de recherche, partager en équipe) passent dans les notes.

## Écarté

- Les méthodes propres à un projet : PARA (on garde « il propose le rangement, tu valides »), ADR et memo log (on garde « chaque décision et son pourquoi »), YAGNI et KISS (on garde le travers « il en fait trop »), Party Mode, le seuil de tokens de BMAD.
- Les langues des fichiers et des commits (noms en anglais, contenu en français) : une convention de devs.
- La PR « pré-mergée » et le statut de sprint : trop propres à une équipe. Il reste « un workflow adapté à tes habitudes ».
- Le mot « worktree » : on dit « chacune sur sa copie du projet ».
- « Il prend tout à la lettre » : couvert par l'intro (on lui parle comme à un humain).

## Points à trancher

- Le deck compte 44 slides pour 60 minutes ; les slides de problème se passent vite, mais la version courte (tiroirs 1 et 2) reste à minuter.
- La maquette de PR est dessinée en HTML : une vraie capture de GitHub, ou une démo en direct du cycle, parlerait davantage.
- « Ton AGENTS.md » est une simplification : le nom du fichier personnel dépend de l'outil. À vérifier pour chaque harnais cité avant de le montrer.
- Les pratiques citées sont-elles toutes à présenter comme recommandées, ou certaines comme « retour d'expérience à nuancer » (taille de contexte, distinction décision / question close) ?
