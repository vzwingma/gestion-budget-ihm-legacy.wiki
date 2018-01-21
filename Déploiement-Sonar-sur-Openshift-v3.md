Cette page présente les étapes permettant de déployer Sonar sous la plateforme [Openshift v3](https://manage.openshift.com/)

1. [Schéma](D%C3%A9ploiement-Sonar-sur-Openshift-v3#sch%C3%A9ma)
2. [Paramétrage du stockage](D%C3%A9ploiement-Sonar-sur-Openshift-v3#param%C3%A9trage-de-lespace-de-stockage)
3. [Déploiement de l'application](D%C3%A9ploiement-Sonar-sur-Openshift-v3#d%C3%A9ploiement-de-lapplication)
4. [Déploiement automatique](D%C3%A9ploiement-Sonar-sur-Openshift-v3#configuration-du-red%C3%A9ploiement-du-conteneur)

## Schéma

L'infrastructure est présenté de la manière suivante : 

![Architecture deploiement Sonar](https://raw.githubusercontent.com/wiki/vzwingma/gestion-budget/img/deploiement-sonar.png)

## Paramétrage de l'espace de stockage

La base de données h2 utilisée en interne de `Sonarqube` enregistre ses données dans le répertoire `/opt/sonarqube/data`
Il s'agit de créer un espace de stockage, extérieur au conteneur, monté sur ce répertoire.

Dans `Storage \ Create storage`, créer un nouvel espace de stockage

      storage class : ebs
      Capacity : 1 GiB
      Access mode : RWO

## Déploiement de l'application

### Instanciation du conteneur 

Dans `Browse Catalog / Deploy Image`

   Image Name : [openshiftdemos/sonarqube:6.5](https://hub.docker.com/r/openshiftdemos/sonarqube/)

Avec les paramètres suivants : 

     - name : Nom de l'application

     - environnement variables : 
            * aucune

     - labels : 
            * env : rec
            * app : gestion-budget

     - storage : 
            * storage : <nom du stockage créé>
            * mount path : /opt/sonarqube/data
            * subpath : data

     - storage : 
            * storage : <nom du stockage créé>
            * mount path : /opt/sonarqube/extensions
            * subpath : extensions



### Configuration des ressources

Dans `Application / Deployments / edit ressources limit`

     - core : 
          * Request : 1 CPU
          * Limit   : 2 CPU
     - RAM : 
          * Request : 1 Gib
          * Limit   : 1 Gib

### Accès depuis l'extérieur

Dans `Application \ Routes` , ajouter une route : 

     - hostname : <laisser vide>
     - Path : /
     - Service : <sélectionner le service sonarqube>
     - Target port : 9000 -> 9000
     - Security : 
         - Secure route : oui
         - TLS Termination : Edge
         - Insecure Trafic : Redirect


## Configuration du redéploiement du conteneur

Par défaut, la stratégie de déploiement est de type [RollingStrategy](https://docs.openshift.com/online/dev_guide/deployments/deployment_strategies.html#when-to-use-a-rolling-deployment) c'est à dire qu'un nouveau pod est démarré avec la nouvelle version de l'application, avant de détruire l'ancien pod. Cela évite l'interruption de service mais demande 2 fois plus de ressources (2 pods pendant le redéploiement). 
Dans le cadre de l'offre gratuite, les ressources sont limitées et il n'est pas possible de réaliser cette stratégie.

Le choix se porte sur la stratégie [Recreate](https://docs.openshift.com/online/dev_guide/deployments/deployment_strategies.html#recreate-strategy). Dans ce mode, l'ancien pod est arrêté avant de recréer le nouveau pod. Ainsi, les ressources sont liberés pour le nouveau pod. L'inconvénient est l'interruption de service entre l'arrêt de l'ancien pod et le démarrage du nouveau.

En cas d'erreur lors du déploiement de la version, le nouveau pod est arrêté, et l'ancien pod est redémarré ((rollback sur le pod précédent)

Dans le menu `Applications\Deployment`, sélectionner le déploiement, puis dans le menu à droite `edit YAML`
Dans le bloc `spec`, modifier les valeurs comme ci dessous : 

     strategy:
       activeDeadlineSeconds: 21600
       recreateParams:
         timeoutSeconds: 600
       resources: {}
       type: Recreate
