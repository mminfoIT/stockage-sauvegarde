# Principes autour du stockage et de la sauvegarde

- [Définition](#definition)
  - [Snapshot vs Sauvegarde](#snapshot-vs-sauvegarde)
- [Types de sauvegarde](#types-de-sauvegarde)
  - [Sauvegarde Complète](#sauvegarde-complete)
  - [Sauvegarde Incrémentielle](#sauvegarde-incrementielle)
  - [Sauvegarde Différentielle](#sauvegarde-differentielle)
- [Supports de sauvegarde](#supports-de-sauvegarde)
  - [Disques durs externes](#disques-durs-externes)
  - [NAS (Network Attached Storage)](#nas-network-attached-storage)
  - [SAN (Storage Area Network)](#san-storage-area-network)
  - [Bandes magnétiques](#bandes-magnetiques)
  - [Cloud](#cloud)
- [Stratégie de sauvegarde 3-2-1](#strategie-de-sauvegarde-3-2-1)
- [Rétention des sauvegardes](#retention-des-sauvegardes)
- [Tests de restauration](#tests-de-restauration)
- [RTO / RPO](#rto-rpo)
  - [RTO (Recovery Time Objective)](#rto-recovery-time-objective)
  - [RPO (Recovery Point Objective)](#rpo-recovery-point-objective)
- [Plan de sauvegarde](#plan-de-sauvegarde)
- [PCA / PRA](#pca-pra)
  - [PCA (Plan de Continuité d’Activité)](#pca-plan-de-continuite-dactivite)
  - [PRA (Plan de Reprise d’Activité)](#pra-plan-de-reprise-dactivite)
  - [PCA vs PRA](#pca-vs-pra)
- [Pour aller plus loin](#pour-aller-plus-loin)

## Définition

La sauvegarde informatique (ou "backup") est un processus consistant à dupliquer des données (fichiers, bases de données, configurations) vers un ou plusieurs emplacements, dans le but de les protéger contre la perte de données due à une panne, une erreur humaine, une cyberattaque, ou un sinistre. Elle permet selon le plan de sauvegarde, une restauration plus ou moins rapide en cas de besoin. Ces délais seront définis afin de respecter les exigences en termes de RPO (Recovery Point Objective) et RTO (Recovery Time Objective).

Points à retenir :

- La sauvegarde ne protège pas les données contre les attaques ou la perte ; elle permet de s’en remettre.
- Elle peut être manuelle ou automatique, locale ou distante, complète ou partielle.
- Une bonne stratégie de sauvegarde inclut entre autres, la fréquence, la rétention, le support et des tests de restauration réguliers.

### Snapshot vs Sauvegarde

Avant de rentrer dans les différentes manières de sauvegarder nos données il est important de faire un arrêt sur la différence entre une sauvegarde et un snapshot (terme souvent utilisé dans le cadre d’infrastructures virtuelles)

Tout d’abord, le snapshot d’une machine virtuelle n’est pas une sauvegarde de celle-ci. C’est un outil complémentaire, utile pour les retours rapides en arrière, mais pas fiable ni suffisant pour la protection des données à long terme.

|     | **Snapshot** | **Sauvegarde** |
| --- | --- | --- |
| Définition | Capture de l'état complet d’une VM à un instant T : mémoire, disques, configuration | Copie complète ou partielle des fichiers et disques durs virtuels de la VM |
| Temps de création | Très rapide (quelques secondes à minutes). | Plus long (minutes à heures selon la taille). |
| Stockage | Généralement stocké sur le même datastore que la VM. | Peut être stockée sur un autre support : NAS, SAN, Cloud, disque externe. |
| Usage | Principalement utilisé pour revenir rapidement en arrière (tests, mises à jour). | Utilisé pour la protection contre les pertes de données, archivage, restauration après sinistre. |
| Durée de vie | Temporaire – ne doit pas être conservé trop longtemps (risque de corruption, impact performance). | Persistante – conservée selon une stratégie de rétention (jours, semaines, mois). |
| Sécurité | Faible : si le datastore est perdu, le snapshot est perdu aussi. | Plus sécurisée : généralement hors site ou sur autre support. |
| Impact sur les performances | Oui, en particulier si plusieurs snapshots sont enchaînés. | Aucun impact une fois la sauvegarde effectuée. |

## Types de sauvegarde

### **Sauvegarde Complète**

- **Définition** : Sauvegarde intégrale de toutes les données.
- **Avantages** : Restauration simple (une seule archive).
- **Inconvénients** : Long et demande beaucoup d’espace.
- **Utilisation** : Fréquence réduite (généralement planifiée une fois par semaine voire une fois par mois)

### **Sauvegarde Incrémentielle**

- **Définition** : Sauvegarde uniquement des changements depuis la dernière sauvegarde (complète ou incrémentielle).
- **Avantages** : Moins d’espace et de temps requis.
- **Inconvénients** : Processus de restauration plus complexe, car il faut appliquer la sauvegarde complète initiale suivie de chaque incrément.
- **Utilisation** : Fréquence élevée (généralement quotidienne, en combinaison de sauvegardes complètes régulières)

### **Sauvegarde Différentielle**

- **Définition** : Sauvegarde de toutes les modifications depuis la dernière sauvegarde complète.
- **Avantages** : Restitution rapide en utilisant la dernière sauvegarde complète et la sauvegarde différentielle la plus récente.
- **Inconvénients** : Peut devenir volumineuse avec le temps.
- **Utilisation** : Fréquence moyenne (généralement utilisée afin d’avoir un compromis entre la rapidité de sauvegarde et simplicité de restauration)

![](./attachments/sauvegardes.drawio.png)

## Supports de sauvegarde

### **Disques durs externes**

- **Description** : Stockage mobile via connexion USB, eSATA ou Thunderbolt.
- **Avantages** :
  - Facile à utiliser, plug-and-play.
  - Capacité élevée.
  - Relativement peu coûteux (HDD).
  - Les SSD sont rapides et résistants aux chocs.
- **Inconvénients** :
  - Risque de perte/vol/casse.
  - Plus de contraintes pour la sauvegarde automatisée
  - Les HDD sont sensibles aux chocs.
  - Durée de vie limitée (mécanique ou électronique).
- **Usage** :
  - Sauvegarde individuelle ou petit bureau.
  - Archivage manuel.
  - En complément d’une stratégie de sauvegarde

### **NAS (Network Attached Storage)**

- **Description** : Boîtier de stockage connecté au réseau avec plusieurs disques configurables en RAID (Par exemple Synology ou QNAP)
- **Avantages** :
  - Accessible à distance.
  - Sauvegarde automatisée possible.
  - Centralisation des données
  - Sécurisable (RAID, snapshots, quotas…).
- **Inconvénients** :
  - Coût initial élevé en fonction du modèle.
  - Besoin d’un minimum de configuration réseau.
  - Exposition aux cyber-attaques en fonction de la configuration
- **Usage** :
  - PME, environnements collaboratifs.
  - Centralisation des sauvegardes.

### **SAN (Storage Area Network)**

- **Description** : Infrastructure de stockage dédiée, connectée à un réseau haut débit (souvent via Fibre Channel ou iSCSI), permettant l'accès bloc aux données comme s'il s'agissait de disques locaux.
- **Avantages** :
  - Performances élevées (débits rapides, faible latence).
  - Évolutivité (ajout de stockage sans interruption de service).
  - Haute disponibilité (redondance, tolérance aux pannes).
  - Gestion centralisée du stockage pour plusieurs serveurs.
- **Inconvénients** :
  - Coût très élevé (matériel spécialisé, infrastructure réseau dédiée).
  - Complexité de déploiement et d’administration.
  - Nécessite du personnel qualifié.
- **Usage** :
  - Grandes entreprises ayant des besoins importants en performances et en fiabilité.
  - Datacenters, environnements virtualisés.
  - Applications critiques nécessitant un accès rapide et continu aux données (bases de données, ERP, etc.).

### **Bandes magnétiques**

- **Description** : Cassettes pour archivage à long terme de données rarement utilisées, utilisées avec un lecteur de bande.
- **Avantages** :
  - Très grande capacité.
  - Excellent pour l’archivage long terme (jusque 30 ans).
  - Coût au Go très bas.
  - Stockage hors ligne, donc peu exposé aux cyberattaques.
- **Inconvénients** :
  - Temps d’accès lent (accès séquentiel).
  - Nécessite du matériel spécifique.
  - Maintenance des lecteurs et gestion manuelle souvent nécessaire.
- **Usage** :
  - Sauvegardes réglementaires (selon des restrictions précises)
  - Généralement utilisées par les grandes entreprises ou data centers.

### **Cloud**

- **Description** : Service de stockage à distance proposé par un fournisseur (ex. : Google Drive, OneDrive, AWS S3), accessible via Internet, sans gestion locale du matériel. Ce service peut également prendre la forme d’une solution complète de sauvegarde avec planification et restauration (par exemple, Acronis, Veeam Cloud Backup…)
- **Avantages (en fonction du modèle)** :
  - Accessibilité globale (depuis n’importe où avec une connexion Internet).
  - Évolutivité illimitée (ajout de capacité à la demande).
  - Pas de gestion physique du matériel
  - Facturation à l’usage (paiement selon l’espace utilisé).
  - S’inclut parfaitement avec une stratégie 3-2-1
- **Inconvénients (en fonction du modèle)** :
  - Dépendance à Internet
  - Coûts récurrents sur le long terme
  - Moins de contrôle direct sur la localisation
  - Problèmes potentiels de confidentialité selon le fournisseur et la juridiction.
  - Latence possible pour les fichiers volumineux.
- **Usage** :
  - Sauvegardes distantes ou archivage
  - Complément (stratégie 3-2-1) ou alternative aux solutions locales

## Stratégie de sauvegarde 3-2-1

Cette stratégie est une méthode assurant la sécurité des données qui consiste à avoir :

- **3 Copies des données** :
  1. La copie originale (données en production)
  2. Une copie supplémentaire sur support local (disque dur interne ou NAS)
  3. Une copie dans un emplacement hors site (par exemple dans le cloud, sur un serveur distant ou encore un disque externe stocké dans un lieu différent)
- **2 Supports différents** :  
Utiliser par exemple un disque dur et une solution de stockage en cloud ou bien un disque dur et une bande magnétique. La différence de support réduit le risque de défaillance simultanée de supports identiques
- **1 Copie hors site** :  
Au moins une copie doit être stockée hors site (site distant ou dans le cloud) afin d’assurer la résilience face à des sinistres locaux (incendie, vol, inondation…)

Il faut bien avoir en tête que cette stratégie réduit le risque de perte de données car le risque zéro n’existe pas.

Point à retenir :

- La copie hors site permet dans certains cas de sauver les données de l’entreprise
- Chacune des copies a un rôle à jouer en fonction de l’incident
- Une copie locale sera plus rapide à restaurer qu’une copie externe
- Cette stratégie de sauvegarde est à intégrer au PCA/PRA

## Rétention des sauvegardes

La rétention des sauvegardes désigne la durée pendant laquelle les copies de sauvegarde sont conservées avant d’être supprimées ou archivées.

Cette durée va dépendre de plusieurs aspects tels que :

- Les obligations légales ou réglementaires
- Les besoins métiers (historique, audit, restaurations longues)
- La capacité de stockage

Par exemple il est possible d’avoir ce type de rétention :

| **Type de sauvegarde** | **Fréquence** | **Rétention** |
| --- | --- | --- |
| Sauvegarde quotidienne | Chaque jour | 7 jours |
| Sauvegarde hebdomadaire | Chaque Dimanche | 1 mois |
| Sauvegarde mensuelle | Chaque 1er du mois | 1 an |
| Sauvegarde annuelle | Chaque 1er Janvier | 5 ans |

On fait souvent référence à la stratégie GFS (Grand-Father / Father / Son - Grand-Père / Père / Fils)

- **G**rand-Father (mensuelle)
- **F**ather (hebdomadaire)
- **S**on (quotidienne)

## Tests de restauration

Les tests de restauration sont indispensables à la bonne mise en place d’un plan de sauvegarde en effet ceux-ci vont permettre :

- Le calcul des indicateurs d’incidents tel que le RTO et RPO.
- Vérifier que les sauvegardes sont valides et restaurables.
- Identifier et corriger les éventuels problèmes avant un incident réel

Ces tests doivent être documentés dans le plan de sauvegarde (Planification, étapes, résultats, …).

## RTO / RPO

### RTO (Recovery Time Objective)

Temps maximal acceptable pour restaurer le service après une panne.

Par exemple : 4 heures ; Si le système tombe en panne à 10h, il doit être de nouveau opérationnel au plus tard à 14h.

- Le RTO permet de prioriser les systèmes critiques.
- Il sert à définir les besoins en ressources pour redémarrer les systèmes à temps.
- Plus le RTO est court, plus les moyens techniques et humains doivent être réactifs et robustes, il peut parfois être défini à quelques minutes (par exemple pour des systèmes hautement critiques)

### RPO (Recovery Point Objective)

Quantité maximale de données (en temps) qu’on est prêt à perdre.

Par exemple : 8 heures ; Si la dernière sauvegarde date de 8h et que la panne survient à 12h, les données entre 8h et 12h sont perdues. C’est acceptable selon la stratégie car elle est définie sur 8h de données que l’on accepte de perdre. Par contre si la panne survient à 22h et qu’on doit revenir sur la sauvegarde de 8h du matin, cela ne sera pas acceptable car le RPO ne sera pas respecté.

- Plus les sauvegardes sont fréquentes, plus le RPO est bas.
- Le RPO est un objectif défini selon les besoins métier, mais dépend aussi de la stratégie de sauvegarde mise en place.

Ces deux indicateurs (RPO et RTO) doivent être définis dans un plan de sauvegarde et repris dans un PRA. C’est au travers de tests de restauration que ces temps pourront être définis. De manière plus globale il faut prendre en compte les indicateurs d’un incident dans sa globalité.

Autres indicateurs :

- WRT (Work Recovery Time) : le temps qu’il faut pour finaliser la reprise d’activité
- MTD (Maximum Tolerable Downtime) : la durée totale qu’on ne doit jamais dépasser lors d’un incident

![image-20250521-085114.png](./attachments/image-20250521-085114.png)

## Plan de sauvegarde

Voici les éléments principaux que l’on retrouve dans un plan de sauvegarde :

- **Identification des données critiques**
  - Quelles données doivent être sauvegardées ?  
(VM, bases de données, documents, configurations, etc.)
  - Classification par **niveau de criticité** (essentielles, importantes, secondaires)
  - Localisation des données (local, cloud, terminaux, serveurs, etc.)
- **Fréquence des sauvegardes**
- **Types de sauvegarde à utiliser**
- **Type de support de sauvegarde**
- **Stratégie de rétention**
- **Tests de restauration**
- **Objectifs RPO et RTO**
- **Sécurité des sauvegardes**
  - Chiffrement des données
  - Contrôle d’accès (droits, authentification forte)
  - Protection contre les ransomwares
  - Isolation des sauvegardes (air-gap ou immutabilité)
- **Responsabilités**
  - Qui est responsable des sauvegardes ?
  - Qui gère la restauration ?
  - Qui valide les tests ?
- **Documentation et supervision**
  - Journalisation des opérations
  - Suivi des erreurs et alertes
  - Documentation (procédures, inventaires)
- **Conformité et règlementations**
  - Respect des normes (RGPD, ISO 27001, PCI-DSS, etc.)
  - Archivage légal
  - Localisation des données (souveraineté, cloud européen…)

## PCA / PRA

### PCA (Plan de Continuité d’Activité)

**Définition** : Le PCA désigne l’ensemble des mesures préventives mises en place pour garantir la continuité des services critiques d’une organisation en cas d'incident majeur (sinistre, cyberattaque, panne, etc.).

**Objectifs** :

- Éviter l’interruption des activités critiques.
- Maintenir un niveau minimal de fonctionnement.
- Réduire l’impact sur les clients/utilisateurs.

**Ce qu’il contient** :

- Listing des activités critiques.
- Analyse de risques
- Solutions de repli (ex. : redondance, sites secondaires, cloud).
- Organisation humaine et technique pendant la crise.
- Procédures de basculement (temps réel ou quasi-immédiat).

**Exemples de moyens** :

- Serveurs redondants
- Systèmes de haute disponibilité (HA)
- Clustering
- Réplication en temps réel

### PRA (Plan de Reprise d’Activité)

**Définition :** Le PRA est un plan réactif destiné à restaurer les systèmes informatiques (applications, données, infrastructures) après un incident. Il intervient après la coupure pour remettre en service les composants.

**Objectifs :**

- Redémarrer l’activité dans un délai défini (RTO).
- Récupérer les données jusqu’à un point acceptable (RPO).
- Éviter des pertes durables de données ou d’activité.

**Ce qu’il contient : \`**

- Définition des priorités de reprise
- Plan de sauvegarde
- Indicateurs clés (RTO, RPO, MTD et WRT)
- Sites de secours
- Procédures de restauration
- Scénarios de test de reprise

**Exemples de moyens :**

- Sauvegarde/restauration sur un site distant

### PCA vs PRA

| **Critère** | **PCA** | **PRA** |
| --- | --- | --- |
| Objectif | Continuité immédiate | Reprise après interruption |
| Type | Préventif | Curatif |
| Délai | Très court | Variable |
| Moyen technique | Clustering, Réplication… | Sauvegarde/Restauration |

## Pour aller plus loin

[Documentation ANSSI](https://cyber.gouv.fr/publications/fondamentaux-sauvegarde-systemes-dinformation)

[https://www.it-connect.fr/les-sauvegardes-immuables-pour-les-debutants/](https://www.it-connect.fr/les-sauvegardes-immuables-pour-les-debutants/)

[Air-gap vs Immutable Backups](https://www.veeam.com/blog/air-gap-vs-immutable-backups-key-differences.html)