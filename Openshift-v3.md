Cette page présente les étapes permettant de créer l'application sous la plateforme OpenShift v3

## Paramétrage de l'application

Se créer un compte sur [Openshift v3](https://manage.openshift.com/) et créer une application

## Connexion à la BDD

Créer un nouveau service du type "Service" qui pointe vers le port de la BDD

      kind: "Service"
      apiVersion: "v1"
      metadata:
        name: "rec-external-mongodb-service"
      spec:
        ports:
          -
            name: "mongodb"
            protocol: "TCP"
            port: <port de la BDD Mongo>
            targetPort: <port de la BDD Mongo>
            nodePort: 0
      selector: {} 

puis ajouter un service de type "Endpoint" pour accéder à la BDD

      kind: "Endpoints"
      apiVersion: "v1"
      metadata:
        name: "rec-external-mongodb-service" 
      subsets: 
        -
          addresses:
            -
              ip: "54.73.41.8x" << Adresse IP de xxxxxx.mlab.com
          ports:
            -
              port: <port de la BDD Mongo>
              name: "mongodb"

