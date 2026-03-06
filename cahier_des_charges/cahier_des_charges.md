
<img src=../pictures/LOGO_PRINCIPAL_IUT_NANTES_CMJN.png alt="IUT Nantes" width="200"/>

# Cahier des charges fonctionnel - APPLICATION INTELLIGENTE DE SUIVI DE L'ASTHME CHEZ L'ADOLESCENT

## Entête
- Groupe de TD : 1
- Date de démarrage : 03 / 04 / 2024
- Version : 1.0.0 
- Destinataire : Xavier AIME

|Nom | Prénom | mail
| ------ | ------ | ------ |
| Aubusson | Titouan | titouan.aubusson@etu.univ-nantes.fr |
| Aissa | Selma | selma.aissa@etu.univ-nantes.fr |
| Garnier | Erwann | erwann.garnier@etu.univ-nantes.fr |
| Benhammouda--Pozzi | Sofiane | sofiane.benhammouda--pozzi@etu.univ-nantes.fr|


## 1. Présentation générale du problème
### 1.1 Projet

Ce projet consiste à concevoir une application mobile intelligente destinée au suivi de l'asthme chez les adolescents. L'asthme est une maladie chronique inflammatoire, présente une réactivité excessive des bronches à divers facteurs déclenchants tels que l'exercice physique, les allergènes, la pollution atmosphérique, entre autres. L'Organisation Mondiale de la Santé estime que l'asthme touche environ 5 % de la population mondiale, soit environ 300 millions de personnes, dont 3,5 millions en France, avec une prévalence en augmentation chez les adolescents.

#### 1.1.1 Finalités

L'objectif principal est de mettre en place une approche multifactorielle du suivi de l'asthme, prenant en compte les facteurs environnementaux, physiologiques et comportementaux. Cela se fera à travers une application mobile intégrant des capteurs IoT pour la collecte de données, des questionnaires et des algorithmes d'intelligence artificielle pour l'analyse prédictive.
Chacune des crises seront défini selon 3 grandes catégories et résulteront en des réactions différentes :
Zone Rouge : Lorsqu'un adolescent se trouve dans une situation critique (zone rouge), caractérisée par une baisse du taux d'oxygène, un rythme cardiaque élevé et d'autres symptômes alarmants, l'application génère des alertes urgentes et notifie les professionnels de santé.
Zone Orange : Dans des situations moins critiques mais nécessitant une surveillance accrue (zone orange), l'application surveille les constantes vitales, identifie les déclencheurs potentiels et envoie des alertes pour prendre des mesures préventives, telles que l'administration de ventoline.
Zone Verte : Lorsque l'adolescent est dans une situation stable (zone verte), l'application assure un suivi régulier de la prise de traitement, fournit des informations éducatives et envoie les données collectées à l'Espace Numérique de Santé du patient, tout en respectant les règles du RGPD sur les données de santé.
Toute crise résulte en un jeu de données par rapport au déclencheur tel que les données vitales de l’utilisateur, la dernière prise du traitement et le dernier traitement pris, le temps de prise en charge du patient et la durée de la crise et pour finir les données externes tel que la qualité de l’air.

#### 1.1.2 Espérance de retour sur investissement
### 1.2 Contexte
#### 1.2.1 Situation du projet par rapport aux autres projets de l’entreprise

Notre entreprise n’a pas d’autre projet.

#### 1.2.2 Études déjà effectuées

Il existe déjà un produit similaire au nôtre aux États-Unis qui n’est qu’au stade de prototype et qui est développé par l’université de Caroline du Nord. Il s’appelle HET, pour Health and Environmental Tracker. Ce produit fonctionne de la même manière que le nôtre, avec à la fois des capteurs qui calculent la fréquence cardiaque, le rythme respiratoire, le taux d’oxygène dans le sang et l’impédance de la peau. Il y a aussi un bracelet qui possède des capteurs environnementaux qui captent l’humidité ambiante, la température ainsi que la présence de composés organiques volatils et d’ozone. Ce produit prévient également l’utilisateur de l’arrivée d’une crise imminente via une alerte sur le bracelet.

Toutes les données enregistrées par le patch et le bracelet sont associées à celles fournies par un spiromètre, appareil utilisé plusieurs fois par jour pour surveiller la fonction pulmonaire des asthmatiques, et envoyées en permanence à un ordinateur qui – si les facteurs sont détectés – enverra une alerte à l’utilisateur via son bracelet. Celui-ci pourra alors prendre des précautions pour éviter la crise comme arrêter son activité ou changer de lieu.

Il existe aussi déjà des inhalateurs connectés qui relèvent les données environnementales et analysent l’impact qu’elles ont sur l’asthme de l’utilisateur, mesurent l’activité́ physique, corrigent la manipulation du dispositif afin de rendre les inhalations plus efficaces et éditent des historiques quotidiens. Ils fournissent également des conseils ludiques et pratiques sur l’asthme et les allergies, permettent de partager l’historique avec les docteurs ou pneumologues, et alertent si l’utilisateur s’éloigne trop de son inhalateur. Toutes ces données sont renvoyées dans une application sur smartphone.

De plus, il existe aussi des applications qui donnent des conseils aux parents lors de crises d’asthme pour éviter que celles-ci ne s’aggravent et répertorient les données prises lors de la prise de Ventoline.
https://business.ladn.eu/news-business/actualites-startups/airnest-linhalateur-connecte-pour-asthmatiques/
https://www.bfmtv.com/tech/nouveautes-produits/un-bracelet-connecte-et-un-patch-pour-prevenir-les-crises-d-asthme_AN-201606040013.html#:~:text=Il%20s'appelle%20HET%2C%20pour,la%20poitrine%20et%20un%20bracelet.

#### 1.2.3 Études menées sur des sujets voisins

Comme sujet voisin, il existe des dispositifs pour la détection de la glycémie pour le diabète. Ceux-ci sont composés d’un lecteur de glycémie qui, pour certains, sont manuels et prennent des mesures que lorsque leur demande, ou d’autres qui enregistrent le taux de glucose dans le sang en permanence et se connectent à une application pour que l’utilisateur puisse suivre sa glycémie en permanence. De plus, ces applications peuvent aussi prévenir l’utilisateur d’une potentielle hypoglycémie sur leur téléphone pour qu’il puisse agir en conséquence pour éviter la crise. D’autres systèmes peuvent même directement prévenir la crise en injectant automatiquement de l’insuline à l’utilisateur. Ce genre de dispositif est remboursé par la sécurité sociale en France et est facile d’accès. La fourchette de prix pour ce genre de dispositif va d’une quarantaine d’euros pour le minimum à plusieurs centaines d’euros pour les appareils les plus haut de gamme. Les utilisateurs de ce genre de dispositifs les considèrent comme indispensables et en sont satisfaits.
On pourra récupérer de ce genre de produit le même système pour l’application ainsi que les systèmes de communication qui permettent d’assurer l’échange des données entre l’appareil et l’application on pourra aussi récupérer les protocoles de communication et leur manière de stocker les données médicales.

Il existe aussi déjà des capteurs de qualité d’air dans certaines maisons. On pourrait utiliser ces dispositifs dans la maison de nos utilisateurs pour pouvoir détecter la qualité de l’air dans leurs maisons et prévenir les habitants de la maison d’aérer leurs maisons lorsque la qualité de l’air y est mauvaise afin de soulager la personne asthmatique dans leur maison.
On pourra récupérer les valeurs des capteurs de qualité d’air pour l’utiliser lorsque l’utilisateur est chez lui.
Il existe aussi une application qui se nomme Smartasthma. Cette application utilise des inhalateurs connectés qui traitent une courbe de l’évolution de la maladie et qui grâce à un IA évalue les risques de faire une crise, il y a aussi un appareil qui calcule le souffle du patient. De cette application nous pourrons utiliser le même principe d’apprentissage avec des intelligences artificielles afin de pouvoir prédire si l’utilisateur va faire une crise.
https://smartasthma.com/


#### 1.2.4 Suites prévues

L’étape suivante pour le développement de HET est qu’ils ont prévu de développer une application sur smartphone pour prévenir l’utilisateur d’une crise d’asthme et probablement une miniaturisation des dispositifs.

#### 1.2.5 Nature des prestations demandées

On nous demande une surveillance constante de l’état de l’utilisateur via ces données de santé afin de détecter les signes avant-coureurs d’une crise d’asthme afin de pouvoir l’éviter ou au moins de réduire la gravité de celle-ci. On demande au dispositif d’être discret et peu contraignant pour les utilisateurs notamment lorsqu'ils font une activité physique. Le dispositif doit être capable d’appeler les services d’urgences si besoin et prévenir les parents de l’utilisateur. Pour cela notre produit devra collecter des données environnementales tel que la qualité de l’air, la pollution et le pollen, il devra aussi collecter des données physiologiques  tel que le taux d’oxygène dans le sang, rythme cardiaque et la respiration et enfin il collectera des données comportementales. Avec toutes ces données notre produit devra faire un tableau de bord à destination des professionnels de santé sur l'état de santé de l'adolescent par rapport à son asthme et établir un profil de survenue de crise d'asthme et prévenir en amont l'adolescent grâce à des algorithmes d’apprentissage. Et enfin on nous demande de fournir des informations d'éducation thérapeutique, d’envoyer les données sur l'Espace Numérique de Santé Garantir et respecter les règles édictées par le RGPD sur les données de santé.

#### 1.2.6 Parties concernées par le déroulement du projet et ses résultats (demandeurs, utilisateurs)

Les utilisateurs et demandeurs de notre système seraient les adolescents atteints de crise d’asthme.
Les medecins ainsi que les professionels de santé utiliserait l'application.
Les parents et/ou représentant légaux pourront eux aussi avoirs accès au données de leurs adolescents.

#### 1.2.7 Caractère confidentiel s'il y a lieu
Toutes recherches et développement effectués dans le cadre de notre projet resteront confidentiels sauf les parties basées sur des recherches appartenant à autrui.
### 1.3 Énoncé du besoin 
L'objectif principal du projet est de concevoir un dispositif médical destiné à aider les personnes souffrant d'asthme, en mettant l'accent sur les adolescents, qui représentent 40% de la population concernée. Ce dispositif doit permettre de détecter les signes précurseurs d'une crise d'asthme et de les prévenir en mesurant en temps réel le taux d'oxygène, la fréquence respiratoire et le rythme cardiaque. Ces mesures seront utilisées pour définir différentes zones de risque, identifiées par des couleurs (rouge, orange, verte), afin d'alerter l'utilisateur et de l'orienter vers les actions appropriées pour éviter une crise d'asthme.
En résumé, le dispositif vise à rassurer les adolescents et autres utilisateurs quant à leur prise en charge de l'asthme en fournissant une surveillance proactive et des alertes en cas de risque de crise.

*(finalités du produit pour le futur utilisateur tel que prévu par le demandeur)*
### 1.4 Environnement du produit recherché
#### 1.4.1 Listes exhaustives des éléments *(personnes, équipements, matières…)* et contraintes *(e.g. environnement)*
1. Utilisateurs de l’application :

- Adolescents
- Professionnel de santé (médecins généraliste, spécialiste, urgentiste)
- Parents et/ou représentant légaux

2. Équipement et dispositifs

- Capteurs IoT
- Dispositifs de mesure des constantes physiologique (montre connecté, patch connecté)
- Dispositifs de mesures de l’activité physique
- Dispositifs de suivi de la prise de traitement

3. Données collectées

- Oxymétrie (saturation en 02 dans le sang)
- Rythme cardiaque
- Température corporelle
- Température ambiante
- Taux d’humidité
- Taux de COVs atmosphérique (concentration en COVs)
- Taux de CO2 atmosphérique (concentration en C02)
- Taux d’03 atmosphérique (concentration en ozone)
- Taux de pollens (pour les allergiques en plus de l’asthme)

Répartition des contraintes :

1. Sécurité et confidentialité des données :
- Respect du RGPD
- Stockage en ligne seulement sur l’Espace Numérique de Santé (Accès pour médecins ?)
- Sécuriser les transferts de données
2. Conformité réglementaire :
- conforme au réglementation médical
- aux normes de sécurité et fiabilité des dispositifs médicaux pour les mesures (+/- tel marge etc…)
3. Compatibilité des dispositifs :
- Capteurs et dispositifs doivent être compatible avec l’application mobile
- L’application doit assurer une compatibilité peut importe le matériel et l’OS
4. Fiabilité sur mesures :
- Capteur et dispositifs doivent assurer des mesures précises et fiables pour le bon fonctionnement de l'application
- Assurer le bon fonctionnement des capteurs peut importe l’environnement
5. Accessibilité de l’application :
- Rendre attractif et compréhensible l'application pour les adolescents asthmatique
- Rendre l’utilisation agréable et instinctif pour tout les niveau de compétence technologique

#### 1.4.2 Caractéristiques pour chaque élément de l’environnement
##### Utilisateur de l’application :

- Adolescent
    - age : de 12 à 18 ans
    - Niveau de compréhension : Varie selon la compétence technologique 
    - Besoins spécifique : Interface simplifié, navigation instinctive, rappels personnalisé
- Professionnel de santé
   - Généraliste, spécialiste, urgentiste
   - Expertise en asthme chez les adolescents
   - Besoins spécifique : Contacter le patient

##### Équipement et dispositif :

- Capteurs IoT pour la collecte des données :
    - Type de capteurs : Capteurs de pollution, capteurs physiologiques, capteurs de comportement
    - Précision et fiabilité des mesures : Critères de sélection des capteurs en fonction des besoins spécifiques
- Dispositifs de mesure de constantes physiologiques :
    - Montre connectée, patch connecté
    - Mesures disponibles : Rythme cardiaque, saturation en oxygène dans le sang, etc.
    - Autonomie de la batterie : Durée de fonctionnement des dispositifs entre les charges
- Dispositifs de mesure de l'activité physique :
    - Smartphone, bracelet connecté
    - Capteurs utilisés : Accéléromètre, gyroscope
    - Précision des mesures : Fiabilité des données sur l'activité physique
- Dispositifs de mesure de la prise de traitement :
    - Spiromètre connecté, bronchodilatateur (inhalateur) connecté
    - Fonctionnalités : Enregistrement des prises de médicaments, suivi de l'observance du traitement

###### Sources : 
  - Capteurs physiologique  : https://www.irbms.com/capteurs-en-medecine-du-sport-la-forme-connectee/
  - Environnement : https://www.digi.com/blog/post/iot-based-environmental-monitoring
  - Spiromètrie : https://www.ameli.fr/assure/sante/examen/exploration/deroulement-spirometrie
  - Inhalateur : https://www.aptatio.com/realisations/inhalateur-connecte/

##### Données collectées :

- Oxymétrie (saturation en 02 dans le sang)
    - Type mesure :  en % dans le sang 

- Rythme cardiaque
  - Type mesure : BPM ()

- Température corporelle
  - Type mesure : °C

- Température ambiante
   - Type mesure : °C

- Taux d’humidité
     - Type mesure : en % 
- Taux de COVs atmosphérique (concentration en COVs)
    - Type mesure : en ppm 
- Taux de CO2 atmosphérique (concentration en C02)
    - Type mesure : en ppm
- Taux d’03 atmosphérique (concentration en ozone)
   - Type mesure : en ppb (partie par milliard)
- Taux de pollens (pour les allergiques en plus de l’asthme)
    - PPM
    - Prendre les données publics (géolocalisation)

###### Sources :
  - Comprendre saturation 02 dans sang : https://www.hopkinsmedicine.org/health/treatment-tests-and-therapies/pulse-oximetry
  - Comprendre la saturation en % pour l'humidité : https://www.livescience.com/what-is-relative-humidity)
  - Composé atmosphérique :https://www.idrgroupe.com/fr/analyseur-d-air/comprendre-les-valeurs-et-taux-affich%C3%A9s-par-les-capteurs
  - Mesure du pollen : https://www.kleenex.fr/alertes-pollens
## 2. Expression fonctionnelle du besoin

![usecase](../pictures/usecase.png)
*Le __Diagramme de cas d’utilisation__, à priori chaque cas d’utilisation correspond à une fonction. Le diagramme de cas d’utilisation inclut la description détaillée de chaque cas d’utilisation (cf. cours de CO-C).*

*Chaque fonction doit être classée selon différents critères :*
- *coefficient de pondération (de 1 à 5) : selon la valeur, l’importance de la fonction*
- *critère d’appréciation : comment sera apprécié le succès de la réalisation d’une fonction (« doit rendre le résultat correct en moins de x sec. »)*
- *niveau d’un critère d’appréciation (« x de 1 à 3 sec. Acceptables »)*
- *niveau de flexibilité (« 90% dans l’intervalle, 10% à 1 sec. au delà »)*
*On peut regrouper les fonctions dans le __tableau fonctionnel__ selon ces critères puis détailler chacune des fonctions dans les sous-sections suivantes*


### 2.1 Fonctions de service et de contrainte
#### 2.1.1 Fonctions de service principales 
*(qui sont la raison d’être du produit)*
##### 2.1.1.1 Description et détail

| Fonction                                               | Description                                                                                                                                                                                           |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Patient envoie ses données                             | Permet au patient d'envoyer ses données de santé, telles que les signes vitaux, les symptômes et les résultats de tests, depuis des dispositifs connectés vers la plateforme de l'application mobile. |
| Médecin, pharmacien peuvent accéder aux données        | Autorise les professionnels de santé à accéder aux données de santé des patients stockées sur la plateforme de l'application mobile pour évaluer leur état de santé et fournir des soins appropriés.  |
| Urgentiste est prévenue si crise d’asthme              | Détecte les signes d'une crise d'asthme chez un patient et alerte automatiquement l'urgentiste en cas d'urgence pour une intervention rapide.                                                         |
| Prevenir patient si risque de crise                    | Analyse les données de santé pour détecter les signes précurseurs d'une crise d'asthme potentielle et informe le patient pour prévenir la survenue de la crise.                                       |
| Mesurer données santé utilisateur                      | Collecte et enregistre les données de santé spécifiques de l'utilisateur, telles que la pression artérielle, la fréquence cardiaque, etc., pour un suivi régulier de son état de santé.               |
| Mesurer données environnementales                      | Collecte des données environnementales telles que la qualité de l'air, le niveau de pollution, etc., pour évaluer les risques potentiels pour la santé de l'utilisateur.                              |
| Fournir un tableau de bord (au professionnel de santé) | Génère un tableau de bord détaillé contenant les données de santé du patient à l'intention des professionnels de santé pour une meilleure prise de décision et un suivi approprié.                    |
| Informer utilisateur                                   | Envoie des notifications et des alertes à l'utilisateur pour l'informer des événements importants liés à sa santé, tels que la détection de risques ou les résultats d'analyses.                      |
| Alerter utilisateur                                    | Envoie des alertes urgentes à l'utilisateur en cas de situations critiques ou d'urgences médicales nécessitant une intervention immédiate pour assurer sa sécurité et sa santé.                       |
| Envoi données anonymisé sur L’ENS                      | Transmet de manière anonymisée les données de santé des patients à un Espace Numérique de Santé pour une analyse à grande échelle tout en préservant la confidentialité des informations.             |
| Accèdent aux données du patient                        | Permet aux professionnels de santé d'accéder aux données du patient stockées sur la plateforme de l'application mobile pour une meilleure compréhension de son état de santé.                         |

##### 2.1.1.2 Critères d’appréciation et les niveaux qui les caractérisent 
*(Niveaux dont l’obtention est imposée)*

| Fonction                                              | pondérée | critères d’appréciation                   | niveau d’un critère d’appréciation          | niveau de flexibilité (justifier)                                                                                                   |
| ------------------------------------------------------ |----------| ----------------------------------------- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Patient envoie ses données                             | 4        | précision des donnée                      | erreur < 5%                                 | 90% de précision dans l’intervalle, 10% de marge d'erreur acceptée au-delà                                                          |
| Médecin, pharmacien peuvent accéder aux données        | 5        | données exploitables et compréhensible    | Qualité des données                         | 90% de données exploitables et compréhensibles dans l’intervalle, 10% de données non pertinentes acceptables                        |
| Urgentiste est prévenue si crise d’asthme              | 5        | délai de prévention                       | Action dans les 5 secondes                  | 90% de prévention dans l’intervalle, 10% à 1 sec. au-delà                                                                           |
| Prevenir patient si risque crise                       | 4        | délai pour prévenir                       | Action dans les 5 secondes                  | 90% de prévention dans l’intervalle, 10% à 1 sec. au-delà                                                                           |
| Mesurer données santé utilisateur                      | 3        | précision des mesures                     | Erreur inférieure à 5%                      | Précision de 90% dans l’intervalle, 10% à 1 sec. au-delà                                                                            |
| Mesurer données environnemental                        | 3        | précision des mesures                     | Erreur inférieure à 2.5%                    | Marge d'erreur de +/- 2% dans l’intervalle, +/- 3% au-delà                                                                          |
| Fournir un tableau de bord (au professionnel de santé) | 2        | envoi d’un tableau complet                | Qualité de l'envoi                          | 80% d'envoi complet et bien organisé dans l’intervalle, 20% partiel ou désorganisé accepté                                          |
| Informer utilisateur                                   | 2        | notifier de manière voyante l’utilisateur | Réactivité de la notification et visibilité | 90% de notifications visibles dans l’intervalle, 10% à 1 sec. au-delà                                                               |
| Alerter utilisateur                                    | 5        | envoi de l’alerte assez rapidement        | Réactivité de l'alerte                      | 90% d'alertes envoyées dans les 5s, 10% à 1 sec. au-delà                                                                            |
| Envoi données anonymisé sur L’ENS                      | 4        | délai d’envoi                             | Action dans les 5 minutes                   | 90% d'envoi dans les 5 minutes, 10% à 1 minute au-delà                                                                              |
| Accèdent aux données du patient                        | 4        | données lisible, et compréhensible        | Qualité de l'accès aux données              | 90% de données lisibles et compréhensibles dans l’intervalle, 10% de données partiellement lisible ou incompréhensibles acceptables |

#### 2.1.2 Fonctions de service complémentaires 
*(qui améliorent, facilitent ou complètent le service rendu)*

##### 2.1.2.1 Description et détail
| Fonction                             | Description                                                                                                                                                                         |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Suivi de l'observance thérapeutique  | Permet de suivre et d'enregistrer l'observance du traitement médical prescrit par le médecin, en surveillant la régularité et la conformité aux doses recommandées.                 |
| Analyse de tendances et prévisions   | Utilise des algorithmes prédictifs pour analyser les données de santé collectées sur une période donnée et identifier les tendances futures pour une meilleure gestion de l'asthme. |
| Suivi de l'exposition aux allergènes | Enregistre les niveaux d'exposition aux allergènes environnementaux tels que les pollens, les moisissures, etc., pour identifier les déclencheurs potentiels de crises d'asthme.    |
##### 2.1.2.2 Critères d’appréciation et les niveaux qui les caractérisent 
*(Niveaux dont l’obtention est imposée)*

*(Niveaux souhaités mais révisables)*


|Critère d’appréciation|Pondération|Niveau (obligatoire)|Niveau (souhaité)|Niveau de flexibilité (justification)|
|---|---|---|---|---|
|Fiabilité du suivi de l'observance thérapeutique|4|Plus de 95% des prises de médicaments enregistrées correctement|100% des prises de médicaments enregistrées correctement|+/- 1% (pourcentage de marge d'erreur acceptable pour les enregistrements de médicaments)|
|Exactitude des prévisions de crises d'asthme|5|Prévisions correctes dans 80% des cas|Prévisions correctes dans 90% des cas|+/- 1% (pourcentage de marge d'erreur acceptable pour les prévisions de crises d'asthme)|
|Précision de l'identification des allergènes|3|Plus de 90% de précision dans l'identification des allergènes|95% de précision dans l'identification des allergènes|+/- 0.5% (pourcentage de marge d'erreur acceptable pour l'identification des allergènes)|
#### 2.1.3 Contraintes 
*(limitations à la liberté du concepteur-réalisateur)*


- Conformité avec la réglementation sur les dispositifs médicaux et la protection des données de santé, notamment le RGPD.
- Respect des normes de sécurité pour garantir la confidentialité et l'intégrité des données des utilisateurs.
- Utilisation exclusive de capteurs et de technologies approuvés et sécurisés pour la collecte des données de santé.
- Intégration avec l'Espace Numérique de Santé pour le transfert sécurisé des données des patients.

## 3. Cadre de réponse
*__Diagramme de classes métiers__ : à base de classes métiers (des concepts indépendants de la programmation, avec des attributs mais sans méthodes, ainsi que des relations entre les concepts sur les agissements des classes métiers les unes sur les autres)*
![class](../pictures/class.png)
*Synthèse des jalons : __tables synthétiques des jalons__ du projet.*
### 3.1 *Pour chaque fonction : fonction 1*
#### 3.1.1 Solution proposée
*Tâches à réaliser pour la solution -> __WBS__*
- Patient envoie ses données 
![class](../pictures/patientenvoie.png)
- Médecin, pharmacien peuvent accéder aux données
![class](../pictures/accesdonnees.png)
- Urgentiste est prévenue si crise d’asthme
![class](../pictures/prevenirurgentiste.png)
- Prévenir patient si risque crise
![class](../pictures/prevenirpatient.png)
- Mesurer données santé utilisateur
![class](../pictures/mesurer.png)
- Mesurer données environnemental
![class](../pictures/DonneesEnvironementales.png)
- Fournir un tableau de bord (au professionnel de santé)
![class](../pictures/TableauDeBord.png)
- Envoi données anonymisé sur L’ENS
![class](../pictures/EnvoisENS.png)
- Accèdent aux données du patient
![class](../pictures/DonnéesPatients.png)

*Description de __scénarios__ (potentiellement avec un Diagramme de séquence)*
![class](../pictures/sequence.png)
*__Jalon__ : date à laquelle la fonction doit être livrée.*

# 3.2 Fonction 1 : Patient envoie ses données
### 3.2.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
Critère: Précision des Données
Niveau Attendu: Erreur < 5%, 90% de précision dans l’intervalle, 10% de marge d'erreur acceptée au-delà.
Modalités de contrôle: Vérification des données collectées par rapport aux mesures de référence, audits réguliers des données transmises.
### 3.2.3 Part du prix attribué à chaque fonction
Capteurs et dispositifs de collecte: 50%
Développement de l'interface d'envoi de données: 30%
Tests et validation de la précision des données: 20%

# 3.3 Fonction 2 : Médecin, pharmacien peuvent accéder aux données
### 3.2.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
Critère: Données exploitables et compréhensibles
Niveau Attendu: 90% de données exploitables et compréhensibles dans l’intervalle, 10% de données non pertinentes acceptables.
Modalités de contrôle: Évaluation par les professionnels de santé, tests d'utilisabilité des interfaces de consultation des données.
### 3.2.3 Part du prix attribué à chaque fonction
Développement de l'interface de consultation: 50%
Qualité des données et leur présentation: 30%
Tests et validation par les professionnels de santé: 20%

# 3.4 Fonction 3 : Urgentiste est prévenu si crise d’asthme
### 3.4.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
Critère: Délai de prévention
Niveau Attendu: Action dans les 5 secondes, 90% de prévention dans l’intervalle, 10% à 1 sec. au-delà.
Modalités de contrôle: Simulations de crises d’asthme, mesure des temps de réponse des notifications.
### 3.4.3 Part du prix attribué à chaque fonction
Système de détection des crises: 40%
Infrastructure de notification: 40%
Tests et validation de la rapidité des notifications: 20%

# 3.5 Fonction 4 : Prévenir patient si risque crise
### 3.5.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
Critère: Délai pour prévenir
Niveau Attendu: Action dans les 5 secondes, 90% de prévention dans l’intervalle, 10% à 1 sec. au-delà.
Modalités de contrôle: Tests de simulation de risque, mesure des temps de notification.
### 3.5.3 Part du prix attribué à chaque fonction
Système de détection des risques: 50%
Infrastructure de notification: 30%
Tests et validation de la rapidité des notifications: 20%

# 3.6 Fonction 5 : Mesurer données santé utilisateur
### 3.6.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
Critère: Précision des mesures
Niveau Attendu: Erreur inférieure à 5%, Précision de 90% dans l’intervalle, 10% à 1 sec. au-delà.
Modalités de contrôle: Calibration régulière des capteurs, comparaisons avec mesures de référence.
### 3.6.3 Part du prix attribué à chaque fonction
Capteurs physiologiques: 60%
Intégration des capteurs avec l'application mobile: 30%
Tests et validation des mesures: 10%

# 3.7 Fonction 6 : Mesurer données environnementales
### 3.7.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
Critère: Précision des mesures
Niveau Attendu: Erreur inférieure à 2.5%, Marge d'erreur de +/- 2% dans l’intervalle, +/- 3% au-delà.
Modalités de contrôle: Calibration régulière des capteurs, comparaisons avec mesures de référence.
### 3.7.3 Part du prix attribué à chaque fonction
Capteurs environnementaux: 70%
Intégration des capteurs avec l'application mobile: 20%
Tests et validation des mesures: 10%

# 3.8 Fonction 7 : Fournir un tableau de bord (au professionnel de santé)
### 3.8.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
Critère: Envoi d’un tableau complet
Niveau Attendu: 80% d'envoi complet et bien organisé dans l’intervalle, 20% partiel ou désorganisé accepté.
Modalités de contrôle: Tests d'envoi et de réception des tableaux de bord, retour d’expérience des professionnels de santé.
### 3.8.3 Part du prix attribué à chaque fonction
Développement du tableau de bord: 50%
Qualité des données et leur organisation: 30%
Tests et validation avec les professionnels de santé: 20%

# 3.9 Fonction 8 : Informer utilisateur
### 3.9.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
Critère: Notifier de manière voyante l’utilisateur
Niveau Attendu: 90% de notifications visibles dans l’intervalle de 5 secondes, 10% à 1 sec. au-delà.
Modalités de contrôle: Tests utilisateurs, validation de la visibilité et de la réactivité des notifications.
### 3.9.3 Part du prix attribué à chaque fonction
Développement du système de notification: 60%
Tests et validation de la visibilité des notifications: 40%

# 3.10 Fonction 9 : Alerter utilisateur
### 3.10.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
Critère: Envoi de l’alerte assez rapidement
Niveau Attendu: 90% d'alertes envoyées dans les 5s, 10% à 1 sec. au-delà.
Modalités de contrôle: Tests d'envoi et de réception des alertes, mesure des temps de réponse.
### 3.10.3 Part du prix attribué à chaque fonction
Développement du système d'alerte: 60%
Tests et validation de la rapidité des alertes: 40%

# 3.11 Fonction 10 : Envoi de données anonymisées sur l’Espace Numérique de Santé (ENS)
### 3.11.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
Critère: Délai d’envoi
Niveau Attendu: Action dans les 5 minutes, 90% d'envoi dans les 5 minutes, 10% à 1 minute au-delà.
Modalités de contrôle: Tests de transmission des données anonymisées, vérification des délais d'envoi.
### 3.11.3 Part du prix attribué à chaque fonction
Développement de l'interface de transmission: 50%
Système d'anonymisation des données: 30%
Tests et validation des délais d'envoi: 20%

# 3.12 Fonction 11 : Accéder aux données du patient
### 3.12.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
Critère: Données lisibles et compréhensibles
Niveau Attendu: 90% de données lisibles et compréhensibles dans l’intervalle, 10% de données partiellement illisibles ou incompréhensibles acceptables.
Modalités de contrôle: Tests utilisateurs, validation de la lisibilité et de la compréhension des données par les professionnels de santé.
### 3.12.3 Part du prix attribué à chaque fonction
Développement de l'interface de consultation: 50%
Qualité des données et leur présentation: 30%
Tests et validation avec les professionnels de santé: 20%

# 3.13 Pour l’ensemble du produit
### 3.13.1 Prix de la réalisation de la version de base
Étude de Marché:
Coût des capteurs connectés (oxymétrie, rythme cardiaque, etc.): 30€ par capteur en moyenne.
Coût des dispositifs de collecte des données environnementales: 20€ en moyenne par capteur.
Développement de l'application mobile (design, développement, tests): 90,000€.
Sécurisation et conformité RGPD: 30,000€.
Total estimé pour la version de base: 120,000€.
### 3.13.2 Options et variantes proposées non retenues au cahier des charges
Module de téléconsultation intégré.
Support multilingue pour l'application.
### 3.13.3 Mesures prises pour respecter les contraintes et leurs conséquences économiques
Conformité RGPD: Mise en place de mesures de sécurité renforcées, coûts de formation et d’audit augmentés.
Interopérabilité avec d'autres systèmes de santé: Augmentation des coûts de développement pour assurer une compatibilité maximale et augmentation de la sécurité au maximum.
### 3.13.4 Outils d’installation, de maintenance … à prévoir
Documentation technique détaillée.
Outils de diagnostic pour les professionnels de santé.
Formation des utilisateurs et des professionnels de santé.
### 3.13.5 Décomposition en modules, sous-ensembles
Module de collecte de données (capteurs de santé, capteurs environnementaux).
Module d'analyse des données (algorithmes de détection de crise, prédiction de risque).
Module de notification (notifications utilisateurs, alertes professionnels de santé).
Module de consultation (interfaces pour professionnels de santé, tableau de bord).
### 3.13.6 Perspectives d’évolution technologique
Intégration de l'intelligence artificielle pour des prédictions de santé plus précises.
Expansion vers des dispositifs portables et wearables.

#### Sources : 
source pour le prix des capteurs
https://www.securimed.fr/electrodes-surveillance-ecg-3m-trade-red-dot-trade-2239.html?gad_source=1&gclid=CjwKCAjwvIWzBhAlEiwAHHWgvcBdjAXHSURGYYe0tXKQJnAOtJmqgeXcEL7jOVBu2gpwha4jsGY0dxoCYlQQAvD_BwE#101VAC

https://securimed.fr/materiel-diagnostic/diagnostic-cardiaque/oxymetres-pouls

https://www.reichelt.com/fr/fr/capteur-combo-pression-humidit-temp-rature-bme-280-p159825.html?r=1
## 4 Prévisions de fiabilité – Gestions des risques

### 4.1 Risques à la réalisation
*__Profils de risques__ pour chaque fonction de service*

Des fonctions de services ont été regroupées pour faciliter la lisibilité (e.g., Alertes et notifications contient "Informer Utilisateur" et "Alerter Utilisateur"). La plupart ont aussi été renommées pour plus de compréhension.

1. **Surveillance des constantes physiologiques**
  - Risque de mesure inexacte : Capteurs défectueux ou mauvaise utilisation par les utilisateurs.
  - Risque de transmission des données : Problèmes de connexion entre les capteurs et l'application mobile.
  - Risque de traitement des données : Algorithmes de traitement inappropriés ou biaisés.

2. **Surveillance des facteurs environnementaux**
  - Risque de capteurs environnementaux défaillants : Pannes ou dysfonctionnements des capteurs.
  - Risque de collecte de données incorrecte : Mesures inexactes dues à des interférences ou des environnements changeants.

3. **Suivi des traitements**
  - Risque de non-adhésion : Utilisateurs oublient de suivre les recommandations ou les rappels.
  - Risque de données incorrectes : Mauvais enregistrement des prises de médicaments.

4. **Alertes et notifications**
  - Risque de non-réception des alertes : Problèmes de réseau ou de paramétrage des notifications.
  - Risque de fausses alertes : Algorithmes générant des alertes non justifiées.

5. **Analyse et prédiction des crises**
  - Risque de prédiction incorrecte : Modèles de machine learning non précis ou mal entraînés.
  - Risque de traitement inapproprié des données : Erreurs dans l'algorithme de prédiction.

6. **Gestion des données et confidentialité**
  - Risque de violation de données : Cyberattaque ou fuites de données.
  - Risque de non-conformité : Non-respect des réglementations RGPD et HDS.

7. **Interface utilisateur**
  - Risque de mauvaise conception : Interface non intuitive ou difficile à utiliser.
  - Risque de compatibilité : Problèmes d'affichage ou de fonctionnement sur différents dispositifs.

Sources :
- Erreurs courantes dans les algorithmes d'apprentissage : https://juliescholler.gitlab.io/publication/m1dm-1920/M1-CM-ErrPred-1920.pdf
- Réglementation données de santé : https://esante.gouv.fr/produits-services/hds

### 4.2 Prévision des défaillances
*Table de défaillance pour chaque fonction de service avec un paragraphe commentant chaque défaillance et/ou chaque cause/effet/détection d’importance notable*

| **Fonction de Service**                    | **Défaillance**                | **Cause**                       | **Effet**                             | **Détection**                         |
|--------------------------------------------|--------------------------------|---------------------------------|---------------------------------------|---------------------------------------|
| **Surveillance des constantes physiologiques** | Mesure inexacte                | Capteurs défectueux             | Données incorrectes                   | Autotests des capteurs                |
|                                            | Transmission des données       | Problèmes de connexion          | Perte de données en temps réel        | Alertes de connexion                  |
|                                            | Traitement des données         | Algorithmes inappropriés        | Analyse biaisée                       | Validation par tests                  |
| **Surveillance des facteurs environnementaux** | Capteurs défaillants           | Pannes ou interférences         | Données environnementales incorrectes | Moniteurs de performance des capteurs |
|                                            | Collecte de données incorrecte | Environnement changeant         | Analyses inexactes                    | Comparaison avec autres sources       |
| **Suivi des traitements**                      | Non-adhésion                   | Utilisateurs oublieux           | Inefficacité du traitement            | Rappels fréquents                     |
|                                            | Données incorrectes            | Mauvais enregistrement          | Suivi incorrect                       | Vérification manuelle                 |
| **Alertes et notifications**                   | Non-réception des alertes      | Problèmes de réseau             | Non-réaction des utilisateurs         | Tests de connectivité                 |
|                                            | Fausses alertes                | Algorithmes imprécis            | Désensibilisation des utilisateurs    | Analyse de faux positifs              |
| **Analyse et prédiction des crises**           | Prédiction incorrecte          | Modèles non précis              | Mauvaises interventions               | Validation continue                   |
|                                            | Traitement des données         | Erreurs algorithmiques          | Crises non prévues                    | Révisions régulières                  |
| **Gestion des données et confidentialité**     | Violation de données           | Attaques cybernétiques          | Fuite de données sensibles            | Audits de sécurité                    |
|                                            | Non-conformité                 | Non-respect des réglementations | Sanctions légales                     | Contrôles de conformité               |
| **Interface utilisateur**                      | Mauvaise conception            | Interface non intuitive         | Expérience utilisateur négative       | Tests utilisateurs                    |
|                                            | Compatibilité                  | Problèmes d'affichage           | Dysfonctionnement                     | Tests multi-dispositifs               |

#### Commentaires associés

- Mesure inexacte : Les capteurs défectueux peuvent produire des données erronées, impactant les décisions cliniques. La détection par autotests des capteurs est cruciale pour garantir la fiabilité.
- Non-adhésion aux traitements : Si les utilisateurs ne suivent pas les recommandations, l'efficacité du traitement diminue. Les rappels fréquents aident à atténuer ce risque.
- Violation de données : Les attaques cybernétiques peuvent compromettre les données sensibles. Les audits réguliers de sécurité sont essentiels pour prévenir ces incidents.

### 4.3 Gestion des défaillances

*La __Matrice de criticité__*
*Pour chaque défaillance critique (en zone noire ou proche), un paragraphe expliquant comment
- L’empêcher
- Alerter qu'elle est en voie de se produire
- Réagir quand elle s’est produite*

| Risque                     | Gravité (1-3) | Probabilité (1-3) | Criticité (G x P) |
|----------------------------|---------------|-------------------|-------------------|
| Mesure inexacte            | 3             | 2                 | 6                 |
| Transmission des données   | 3             | 2                 | 6                 |
| Prédiction incorrecte      | 3             | 2                 | 6                 |
| Violation de données       | 3             | 2                 | 6                 |
| Non-adhésion au dispositif | 3             | 3                 | 9                 |
| Fausses alertes            | 2             | 2                 | 4                 |

- Mesure inexacte
  - Empêcher : Calibration régulière et maintenance des capteurs.
  - Alerter : Notifications immédiates en cas d'anomalies détectées par les tests intégrés des capteurs.
  - Réagir : Remplacer les capteurs défectueux et les recalibrer.

- Transmission des données
  - Empêcher : Utilisation de réseaux fiables et protocoles sécurisés.
  - Alerter : Système d'alerte en cas de perte de connexion et support technique.
  - Réagir : Reconnecter manuellement et vérifier la qualité des données après rétablissement.

- Prédiction incorrecte
  - Empêcher : Validation continue et mise à jour régulière des algorithmes de prédiction.
  - Alerter : Notifications lorsque des prédictions ne correspondent pas aux données réelles observées.
  - Réagir : Revoir les modèles de machine learning et ajuster les paramètres pour améliorer la précision.

- Violation de données
  - Empêcher : Implémentation de mesures de sécurité robustes, e.g., pare-feu et chiffrement.
  - Alerter : Détection des intrusions et système d'alerte en temps réel.
  - Réagir : Contenir l'incident, notifier les utilisateurs concernés par les attaques, et renforcer les mesures de sécurité.

- Non-adhésion au dispositiff
  - Empêcher : Sensibilisation continue et éducation des utilisateurs sur l'importance du suivi des traitements.
  - Alerter : Rappels fréquents via notifications et suivi régulier de l'adhésion.
  - Réagir : Contacter les utilisateurs non adhérents pour comprendre les raisons et proposer des solutions adaptées.
  
# 5 Annexe
*Le planning ne fait pas partie de la norme car sa décomposition n’importe pas au client à cette phase du projet. Il n’est alors intéressé que par les jalons qui ponctuent la réalisation des différentes fonctionnalités.
Nous placerons donc le __diagrammes de Gantt__ ici.*

 ## Diagrame de Gant 
 ![Diagrame](../pictures/Gant.png)

###### Outils utilisé durant le projet :

- Diagramme cas d'utilisation, VisualParadigm : https://online.visual-paradigm.com/diagrams/tutorials/use-case-diagram-tutorial/
- Generation de tableau en MD : https://www.tablesgenerator.com/markdown_tables
- Création de diagrame : https://app.diagrams.net
- ChatGPT : 
  - Révision global au niveau de l'orthographe et conseil de mise en page et mise en forme. (synthétiser)
  - Résumé d'article en ligne.
  - Ligne directrice de recherche.
  

###### Compte des heures 

| Nom                | Prenom  | Compte des heures | Travail réalisé                                                                                                  |
|--------------------|---------|-------------------|------------------------------------------------------------------------------------------------------------------|
| Aissa              | Selma   | +15h              | Enoncé projet, expression fonctionnelle du besoin, partie 2.1, orga. humaine de l'équipe (Gestion), gantt        |
| Aubusson           | Titouan | +15h              | la 1.1 , 1.1.1, 1.1.2, les 5 dernier Diagrammes , la partie 3 et le Gantt                                        |
| Benhammouda--Pozzi | Sofiane | +20h              | La partie 1.4, DCU, partie 4 risque, note de cadrage (Gestion), plan de comm. (Gestion), tableau AMDEC (Gestion) |
| Garnier            | Erwann  | +17h              | les 5 premiers diagrammes wbs  le diagramme de séquence et de class métier ainsi que la partie 1.2 et la fin de la partie 3 |