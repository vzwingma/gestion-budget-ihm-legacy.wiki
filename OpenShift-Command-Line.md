## Ligne de commande `oc`

Depuis une plateforme docker, 

- puller l'image 

     `docker pull danielwhatmuff/openshift-oc-docker`

- Puis créer un conteneur à partir de cette image : 

     `docker run -ti --rm danielwhatmuff/openshift-oc-docker bash`

- à l'intérieur de cette image vous pouvez vous connecter à votre espace via la commande : 

     `root@62bdf97e2838:/# oc login https://api.starter-us-east-1.openshift.com --token=xxxx-xxxx-xxxx-xxxx` 
     
     `root@62bdf97e2838:/# oc status` 