# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom : ANDRÉ Axel **
**Groupe : ING2-APP-RS1 **

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > il affiche 3 noeuds ( Il y a 1 serveur et 2 agents)
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > elle montre les conteneur docker en cours d'execution. Un noeud est dans K3d est un conteneur executant K3s

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > un pod, un deployment et un replicaSet ont été créés ainsi qu'un Service web 
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > apes la suppression kubernetes a creer un replicatset qui maintient le nombre de deployement definis dans la commande initiale

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non le replicatsset n'a gardé que l'image du conteneur supprimé et ne réagits plus 
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > le port-forward fait un lien direct avec le conteneur en lien et il ne change pas automatiquement

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > create permet de creer une nouvelle ressource Kubernetes et apply pertmet de creer ou mettre a jour a partir d'un fichier .yml
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > le selector permet au d'identifier les pods vers lesquels rediriger le trafic. Si aucun pod ne correspond au selector, le Service ne peut pas transmettre les requêtes à l'application

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
    [axela-Lenovo ATELIER_KUBERNETES_2026]# kubectl get pods -l app=site -o wide
NAME                   READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
site-75775484b-gn7lk   1/1     Running   0          85s   10.42.0.8   k3d-lab-agent-0    <none>           <none>
site-75775484b-p9g9t   1/1     Running   0          91s   10.42.1.6   k3d-lab-agent-1    <none>           <none>
site-75775484b-qvs8w   1/1     Running   0          85s   10.42.2.5   k3d-lab-server-0   <none>           <none>

   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > 
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > 

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
