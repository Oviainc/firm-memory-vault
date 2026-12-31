# Coffre mémoire de l'entreprise

Le Coffre mémoire de l'entreprise répond aux questions sur une entreprise en citant ses propres documents mot pour mot, avec une référence sur chaque réponse, pour les propriétaires et les petites équipes.

![Aperçu de l'outil : panneau du coffre et panneau de réponse avec une ligne de référence](assets/preview.svg)

**Essayez-le :** https://oviainc.github.io/firm-memory-vault/

## Ce que nous avons construit

Nous avons construit ce coffre pour un problème simple que toute petite entreprise connaît : la réponse existe quelque part dans une politique, une note de prix, des conditions ou une procédure, mais retrouver la formulation exacte prend plus de temps que la question ne le mérite. Le Coffre mémoire de l'entreprise garde ces documents au même endroit et ramène la formulation en quelques secondes.

La recherche est extractive et locale : l'outil trouve et cite des passages de vos propres documents, il ne génère aucun texte nouveau et rien ne quitte l'appareil.

Avec cet outil, nous :

- Ajoutons un **document** avec un titre et un texte collé, en quelques minutes, ou chargeons un fichier texte brut (.txt ou .md) lu localement sur l'appareil
- Donnons à chaque document sa **propre langue**, français, anglais ou espagnol, pour qu'une politique en français et des conditions en espagnol vivent côte à côte dans le même coffre
- Nommons un **responsable du document** pour chaque document, la personne qui le tient à jour, et définissons sa date **à relire avant le** : le responsable et les dates figurent dans la liste des documents, se définissent ou s'effacent depuis la liste à tout moment, un bouton **Marquer comme relu** inscrit le jour où le responsable l'a vérifié et prend la prochaine date de relecture, le tableau de bord compte les documents à relire, et une vue **Par relecture** répartit chaque document entre en retard, à relire sous 30 jours, à jour, ou sans date définie, pour qu'un document que personne ne tient à jour se voie comme tel
- Voyons un **marqueur de relecture en retard sur la référence** chaque fois qu'un passage cité vient d'un document qui a passé sa date de relecture, dans la réponse et sur la réponse imprimée, parce qu'une citation peut être exacte et quand même périmée
- Posons une **question** en mots simples et recevons les meilleurs passages correspondants, cités mot pour mot depuis les documents conservés
- Tenons un **journal des questions avec leurs résultats** : chaque question posée est consignée comme répondue depuis les documents ou sans réponse trouvée, une vue **Questions par résultat** répartit le journal, et une liste **Questions sans réponse** regroupe chaque question sans réponse selon le nombre de fois où elle a été posée, avec la date de la dernière fois, pour que le document manquant soit nommé par les questions elles-mêmes
- Relisons les **questions par mois** : une vue **Questions par mois** regroupe chaque question du journal selon le mois civil où elle a été posée, le mois le plus récent d'abord, avec son nombre de questions, sa part du journal, son nombre de réponses et son nombre de questions sans réponse dans chaque mois, les questions qui ne portent aucune date utilisable restant à part à la fin, pour qu'un mois où les questions ont augmenté, ou où les réponses ont reculé, se lise dans le journal lui-même, mois contre mois
- Relisons les **questions par jour de semaine** : une vue **Questions par jour de semaine** regroupe chaque question du journal selon le jour de semaine où elle a été posée, du lundi au dimanche, avec son nombre de questions, sa part du journal, son nombre de réponses et son nombre de questions sans réponse chaque jour, les questions qui ne portent aucune date utilisable restant à part à la fin, pour qu'un jour où les questions se concentrent, ou où les réponses reculent, se lise dans le journal lui-même, jour contre jour
- Relisons les **documents par langue** : une vue **Documents par langue** regroupe chaque document selon la langue dans laquelle il est écrit, avec son nombre de documents, sa part du coffre, son nombre de mots et son nombre de documents en retard de relecture dans chacune des langues, anglais, français et espagnol, une langue qui ne tient encore aucun document restant à zéro, pour qu'une langue dans laquelle le coffre ne sait pas encore répondre soit visible comme exactement cela
- Relisons les **documents par responsable** : une vue **Documents par responsable** regroupe chaque document selon la personne qui le tient à jour, avec son nombre de documents, sa part du coffre, son nombre de mots et son nombre de documents en retard de relecture sous chaque responsable, les documents qui ne portent aucun responsable restant à part à la fin, pour qu'un document que personne ne tient à jour se voie comme exactement cela
- Relisons les **documents par dernière relecture** : une vue **Documents par dernière relecture** regroupe chaque document selon la date de sa dernière vérification, relu dans les 30 derniers jours, il y a 31 à 90 jours, il y a 91 à 365 jours, il y a plus de 365 jours, ou ne portant encore aucune date de relecture, avec son nombre de documents, sa part du coffre, son nombre de mots et son nombre de documents en retard de relecture dans chaque tranche, pour qu'un document vérifié la semaine dernière et un document jamais vérifié se voient à part
- Voyons une **référence sur chaque passage**, qui nomme le titre du document source, pour que chaque réponse se vérifie d'un coup d'oeil dans l'original
- Lisons un **message clair en cas d'absence de correspondance**, dans la langue de l'interface, plutôt qu'une réponse inventée
- Voyons la **liste des documents et leur nombre** en tout temps, avec le nombre de mots du coffre et un bouton de suppression sur chaque document
- Ouvrons sur une **entreprise fictive de démonstration**, Verano Studio, dont les documents de démonstration en anglais, en français et en espagnol portent une bannière clairement indiquée, pour que la première question ait déjà de quoi répondre ; un clic efface la démonstration définitivement et repart de zéro
- Chargeons **trois documents d'exemple** en un clic pour essayer le coffre aussitôt : une politique de retour en anglais, les horaires et services en français, et les conditions de livraison en espagnol, chacun clairement indiqué comme exemple
- Plaçons le **nom de l'entreprise** dans la ligne d'en-tête et sur les réponses imprimées, pour que le coffre se lise comme l'entreprise à laquelle il appartient
- Imprimons une réponse en page propre depuis le navigateur
- Exportons ou importons une **sauvegarde JSON** du nom de l'entreprise et de chaque document, ainsi que le journal des questions avec le résultat de chaque question posée, pour déplacer le coffre vers un autre appareil ou le garder en sécurité hors ligne

## Pour qui nous l'avons construit

Pour les propriétaires, les gestionnaires et les petites équipes qui répondent sans cesse aux mêmes questions à partir de leurs propres documents : retours, horaires, conditions de livraison, garanties, procédures et règles internes. Surtout pour les équipes qui travaillent dans plus d'une langue et veulent la formulation exacte, et non une reformulation, à chaque fois.

## Les langues, pour de vrai

L'interface porte l'ensemble complet des langues OVIA : un **sélecteur de 76 langues**, l'anglais comme source, les libellés français et espagnols rédigés à la main, et les 73 autres langues passant par le même flux de traduction que le site OVIA. Chaque document porte aussi **sa propre langue**, anglais, français ou espagnol, choisie au moment de l'ajout, et les réponses, le message d'absence de correspondance et l'introduction des réponses sont rédigés dans ces trois langues, sans passer par une traduction mot à mot automatique. Le texte des documents reste exactement tel qu'il a été collé, dans la langue où le document a été rédigé.

## Comment l'avantage se construit

- **Vos documents s'accumulent ici.** Chaque politique, chaque feuille de conditions et chaque procédure ajoutée rend la réponse suivante plus rapide. Cet ensemble croissant et structuré des propres mots de l'entreprise crée un coût de changement qu'aucun dossier vide ne peut égaler.
- **La profondeur des langues fait la différence.** La plupart des outils documentaires traitent les autres langues comme une mince couche de traduction. Nous avons rédigé tout le parcours et les messages en français, en anglais et en espagnol dès le départ, chaque document garde sa propre langue, et l'interface porte 76 langues.
- **Les références créent la confiance.** Chaque passage nomme son document source, donc le coffre ne demande jamais une confiance aveugle. Vérifier une réponse prend quelques secondes, et cette habitude garde le coffre en usage quotidien.
- **La formulation exacte se renforce.** Comme les réponses citent les documents mot pour mot, le coffre récompense des documents tenus à jour : le document se corrige une fois, et chaque réponse future suit.
- **La couverture se relit par langue aussi.** Chaque document est regroupé selon la langue dans laquelle il est écrit, avec les mots et le nombre de retards dans chaque langue, une langue sans document restant à zéro, pour que ce à quoi le coffre sait répondre, et dans quelle langue, se lise dans son propre registre, et non dans les souvenirs.
- **La responsabilité se relit, elle ne se suppose pas.** Chaque document est regroupé selon la personne qui le tient à jour, avec les mots et le nombre de retards sous chaque nom, les documents sans responsable restant à part, pour que qui porte le travail en retard, et quels documents ne portent personne, se lise dans son propre registre, et non dans les souvenirs.
- **La fraîcheur se relit, elle ne se suppose pas.** Chaque document est regroupé selon la date de sa dernière vérification, dans les tranches que les guides de relecture prescrivent, les documents sans date de relecture restant dans leur propre tranche, pour que la fraîcheur réelle du coffre, et quels documents n'ont jamais été vérifiés, se lise dans son propre registre, et non dans les souvenirs.
- **La semaine se relit, elle ne se moyenne pas.** Chaque question est regroupée selon le jour de semaine où elle a été posée, avec ses nombres de réponses et de questions sans réponse ce jour-là, les questions sans date utilisable restant à part, pour que quel jour apporte les questions, et quel jour les laisse sans réponse, se lise dans son propre journal, et non dans les souvenirs.
- **Le temps se relit, il ne se totalise pas.** Chaque question est regroupée selon le mois où elle a été posée, avec ses nombres de réponses et de questions sans réponse dans ce mois, les questions sans date utilisable restant à part, pour que l'évolution de la demande et de la couverture, mois contre mois, se lise dans son propre journal, et non dans les souvenirs.
- **Une question sans réponse fait partie du registre aussi.** Chaque question est consignée avec son résultat, et les questions sans réponse sont regroupées selon le nombre de fois où elles ont été posées, pour que ce à quoi le coffre ne sait pas encore répondre se lise dans son propre journal, et non dans les souvenirs, et que le prochain document à ajouter soit nommé par la demande.
- **La date de relecture fait partie du registre aussi.** Un document sans responsable et sans date de relecture est une réponse que personne ne soutient. Le responsable, la date de dernière relecture et la prochaine date siègent dans le même registre que le texte, la vue Par relecture garde le groupe en retard visible, et la référence elle-même signale un passage dont le document a passé sa date, pour que la formulation périmée soit nommée au lieu d'être crue en silence.
- **Il s'insère dans le travail quotidien.** Répondre aux questions des clients et de l'équipe n'est pas une tâche ponctuelle ; c'est le rythme même de l'entreprise. Un outil placé dans ce rythme reste.
- **Les gens le voient.** Les réponses imprimées portent le nom de l'entreprise et la référence de la source, donc le coffre montre sa valeur chaque fois qu'une réponse se partage.

## Local d'abord et privé

Il n'y a ni compte ni serveur. Tout est stocké uniquement dans le stockage local du navigateur, sur l'appareil où l'outil est utilisé, sous une seule clé de stockage. Rien n'est envoyé nulle part. La recherche se fait sur l'appareil : les documents sont découpés en passages, les passages sont notés selon les mots de la question, et les meilleurs passages sont affichés. Exportez une sauvegarde régulièrement, et importez-la sur un autre appareil au besoin.

## L'utiliser

Ouvrez l'outil, ajoutez le nom de l'entreprise, collez le premier document ou chargez les documents d'exemple, et posez la première question. Aucune inscription ne se met en travers.

## La version gérée : The Firm Remembers

Le Coffre mémoire de l'entreprise est la porte d'entrée gratuite de **The Firm Remembers**, le système OVIA pour la mémoire d'entreprise. Le coffre couvre une personne, un appareil et un ensemble de documents. The Firm Remembers pousse la même idée plus loin pour toute une entreprise : l'ensemble documentaire partagé par toute l'équipe, tenu à jour à mesure que les politiques et les conditions changent, et des réponses disponibles là où le travail se fait, construites à partir des registres déjà tenus ici. Le coffre reste gratuit dans tous les cas ; le système géré est simplement là lorsqu'un seul appareil et une seule paire de mains ne suffisent plus.

## Licence

MIT, voir `LICENSE`.
