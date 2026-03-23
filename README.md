# 🚀 Kubernetes 101 : Guide de Démarrage Local

Ce guide contient les étapes essentielles pour installer un cluster Kubernetes local avec **Minikube** et déployer une application simple.

## 🛠 1. Prérequis- [Docker](https://www.docker.com) installé et lancé.

- [kubectl](https://kubernetes.io) (l'outil de ligne de commande).

## 📥 2. Installation de MinikubeChoisissez la commande selon votre système :
- **macOS :** `brew install minikube`
- **Windows :** `choco install minikube`
- **Linux :** [Téléchargement direct](https://minikube.sigs.k8s.io)

Lancer le cluster :
```bash
minikube start

🚢 3. Déploiement d'une Application (Nginx)Création du déploiement

kubectl create deployment mon-web --image=nginx

Exposition sur le réseau (Service)

kubectl expose deployment mon-web --type=NodePort --port=80

Accéder à l'application

minikube service mon-web --url

------------------------------
📋 4. Aide-mémoire des Commandes (Cheat Sheet)🔍 Observation

* kubectl get pods : Voir l'état des conteneurs.
* kubectl get services : Voir les URLs et ports exposés.
* kubectl describe pod [NOM] : Diagnostiquer un problème.
* kubectl logs -f [NOM] : Voir les logs en temps réel.

⚙️ Gestion

* kubectl scale deployment mon-web --replicas=3 : Passer à 3 instances.
* kubectl exec -it [NOM_POD] -- bash : Entrer dans le conteneur.
* kubectl apply -f fichier.yaml : Déployer via un fichier de configuration.

🧹 Nettoyage

* kubectl delete service mon-web
* kubectl delete deployment mon-web
* minikube stop (Arrête le cluster local)

------------------------------
💡 Le test d'auto-réparation
Pour voir la magie de K8s, supprimez un pod manuellement :
kubectl delete pod [NOM_DU_POD]
Observez K8s en créer un nouveau immédiatement avec kubectl get pods.


