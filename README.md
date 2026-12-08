 # TODO - Projet 4KUBE

## Manifestes
- [x] Deployments (6 composants)
- [ ] Services : ClusterIP en interne, NodePort pour la webapp
- [ ] MongoDB
- [ ] Réplicas + anti-affinity pour la dispo (webapp, gateway, tracker)

## Cluster
- [ ] 3 VMs : 1 master, 2 workers
- [ ] kubeadm + CNI (Calico ou Flannel)
- [ ] `kubectl get nodes` doit montrer 3 noeuds Ready

## High-availability
- [ ] Webapp accessible via NodePort
- [ ] Positions visibles sur la carte
- [ ] Données Mongo conservées après suppression du pod
- [ ] Un worker coupé => l'app reste disponible
