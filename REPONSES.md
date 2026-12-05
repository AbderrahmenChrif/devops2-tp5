# TP5 — Réponses

**Nom Prénom :** Chrif Abderrahmen

> Répondez sous chaque question. Si vous avez utilisé `scripts/rattrapage.sh`, indiquez ici pour quelle(s) partie(s) :

Aucune partie, je n'ai pas utilisé le script de rattrapage.

## Partie 1 — Intégration continue

**Q1.** Mettez en correspondance le job Jenkins `site-cours-ci` de la séance 6 et `ci.yml` : qu'est-ce qui remplace *Provide Node & npm*, l'étape shell, la publication JUnit ? Qui fournit la machine qui exécute le job ?

- *Provide Node & npm* → `actions/setup-node`.
- L'étape shell → les lignes `run:` (`npm ci`, `npm run lint`, `npm run test:unit`).
- La publication JUnit → les annotations dans le résumé du run, qui montrent le test en échec.
- La machine est fournie par GitHub (runner `ubuntu-latest`), pas par nous.

**Q2.** À quoi sert `cache: npm` ? Pourquoi `npm ci` et pas `npm install` en intégration continue ?

`cache: npm` garde les paquets entre les runs, donc la CI est plus rapide.
`npm ci` installe exactement les versions du `package-lock.json` sans le modifier, donc le résultat est toujours le même. `npm install` peut changer les versions.

**Q3.** Le run rouge est apparu *après* le push. Que faudrait-il configurer sur GitHub pour qu'un code rouge ne puisse jamais arriver sur `main` ?

Une règle de protection de la branche `main` : passer obligatoirement par une pull request et exiger que le check de la CI soit vert avant de pouvoir fusionner.

## Partie 2 — Kubernetes

**Q4.** Deployment ou Service : lequel crée les pods, lequel leur donne une adresse ? Pourquoi le front joint-il `http://strapi:1337` et pas l'IP d'un pod ?

Le Deployment crée les pods, le Service leur donne une adresse stable.
On utilise `strapi:1337` parce que l'IP d'un pod change quand il est recréé, alors que le nom du Service ne change pas (résolu par le DNS du cluster).

**Q5.** Qu'avez-vous observé au démarrage de Strapi, sans `depends_on` ? Pourquoi cela finit-il par fonctionner ? À quoi sert la `readinessProbe` ?

Strapi a redémarré 3 fois car PostgreSQL n'était pas encore prêt. Kubernetes le relance automatiquement jusqu'à ce que la base réponde, puis il reste Running.
La `readinessProbe` vérifie que le pod est prêt avant de lui envoyer du trafic.

**Q6.** Après `kubectl delete pod` sur un pod du front, puis sur `postgres-0`, que s'est-il passé ? Pourquoi les cours ont-ils survécu ?

Le Deployment a recréé un nouveau pod front tout de suite, et le StatefulSet a recréé `postgres-0` avec le même nom.
Les cours sont restés parce que les données sont dans un volume persistant (PVC), pas dans le pod.

**Q7.** Le Secret est-il chiffré (`kubectl -n cours get secret cours-secrets -o yaml`) ? Quel est le risque d'un Secret commité dans un dépôt public ? Citez une solution.

Non, il est seulement encodé en base64 (`Y2hhbmdlLW1vaQ==` donne `change-moi`).
Dans un dépôt public, tout le monde peut lire les mots de passe, et ils restent dans l'historique Git.
Solution : Sealed Secrets (ou SOPS, ou External Secrets avec Vault).

## Partie 3 — GitOps

**Q8.** Push ou pull : qui applique les manifests sur le cluster ? Pourquoi la CI n'a-t-elle besoin d'aucun accès au cluster, ni votre poste d'aucune connexion entrante ?

C'est du pull : Argo CD, installé dans le cluster, lit Git et applique les manifests.
La CI écrit seulement dans Git et sur GHCR, elle ne touche jamais au cluster. Argo CD fait lui-même les connexions sortantes vers GitHub, donc rien n'a besoin d'entrer sur mon poste.

**Q9.** Après `kubectl -n cours scale … --replicas=3`, que s'est-il passé ? Dans quel cas `selfHeal` est-il précieux, dans quel cas est-il gênant ?

Argo CD a remis le front à 2 pods en quelques secondes, car Git dit 2.
Précieux : il annule les modifications faites à la main par erreur.
Gênant : quand on veut faire une correction rapide à la main pendant une panne, ou avec un autoscaler qui change le nombre de pods.

**Q10.** Pourquoi a-t-on réglé l'intervalle de lecture de Git à 30 s ? Comment Argo CD serait-il prévenu d'un commit en entreprise ?

Pour voir les changements plus vite pendant le TP (par défaut c'est 3 minutes).
En entreprise, on utilise un webhook : GitHub prévient Argo CD à chaque push.

## Partie 4 — Release de bout en bout

**Q11.** Après le push du nouveau titre sans tag, pourquoi le site n'a-t-il pas changé ? Distinguez intégration continue, livraison continue et déploiement continu.

Sans tag, seule la CI a tourné : aucune nouvelle image n'a été construite et `k8s/` pointait toujours vers la 0.2.0.
- Intégration continue : on teste le code à chaque push.
- Livraison continue : on produit automatiquement une version prête à déployer, mais un humain décide quand (le tag).
- Déploiement continu : chaque changement validé part en production automatiquement.

**Q12.** Décrivez la chaîne qui va du tag `v0.3.0` aux nouveaux pods en citant chaque job et qui fait quoi. Pourquoi le commit du bot ne relance-t-il aucun workflow ?

1. Le tag `v0.3.0` lance `release.yml`.
2. Job `ci` : lint et tests.
3. Job `image` : construit l'image du front et la pousse sur GHCR (`cours-front:0.3.0`).
4. Job `livrer` : met la nouvelle version dans `k8s/kustomization.yaml`, et le bot commite et pousse sur `main`.
5. Argo CD voit le commit et remplace les pods du front un par un.

Le commit du bot est fait avec le `GITHUB_TOKEN`, et GitHub ne relance pas de workflow pour ce jeton (ça évite une boucle infinie).

**Q13.** `v0.3.1` : quel job a échoué, lesquels ont été ignorés ? Pourquoi le cluster n'a-t-il pas bougé ?

Le job `ci` a échoué (test du tri). `image` et `livrer` ont été ignorés (skipped).
Le cluster n'a pas bougé car aucune image n'a été publiée et rien n'a changé dans Git : il est resté en 0.3.0.

**Q14.** Rollback par `git revert` ou par le bouton *Rollback* d'Argo CD : pourquoi Git ? Que montre `git log --oneline k8s/kustomization.yaml` ?

En GitOps, Git est la source de vérité : le revert est tracé dans l'historique et Argo CD l'applique tout seul. Le bouton Rollback mettrait le cluster en désaccord avec Git, et la synchronisation automatique l'annulerait.
`git log --oneline k8s/kustomization.yaml` montre l'historique des versions déployées (les commits « Livre … » et le revert).

**Q15.** Pourquoi `ImagePullBackOff` quand le package est privé ? Comment déployer depuis un registre privé ?

minikube télécharge l'image sans identifiants, donc GHCR refuse si le package est privé.
Solution : créer un Secret `docker-registry` avec un token GitHub, et l'ajouter au pod avec `imagePullSecrets`.

## Partie 5 — Synthèse

**Q16.** Comparez la séance 6 et ce TP (Jenkins / GitHub Actions, Ansible / Argo CD, Compose / Kubernetes, Nexus / GHCR) : un avantage de chaque côté. Kustomize ou Helm : lequel pour votre application, lequel pour installer Argo CD, et pourquoi ?

- Jenkins : on contrôle tout chez nous. / GitHub Actions : rien à installer, le pipeline est dans le dépôt.
- Ansible : peut configurer n'importe quelle machine. / Argo CD : corrige les écarts tout seul, le cluster suit Git.
- Compose : très simple pour une seule machine. / Kubernetes : redémarre les pods, plusieurs répliques, mise à jour sans coupure.
- Nexus : registre privé chez nous. / GHCR : intégré à GitHub, rien à configurer.

Kustomize pour notre application, car nos manifests sont simples et on change seulement la version de l'image.
Helm pour installer Argo CD, car c'est une grosse application déjà packagée en chart, facile à installer et à mettre à jour.

**Q17.** Les tests E2E Playwright ne font pas partie de la chaîne. Où les placeriez-vous dans une chaîne GitOps ?

Après le déploiement sur un environnement de préproduction (staging) : Argo CD déploie en staging, on lance Playwright sur ce site, et seulement si c'est vert on met à jour la version de production dans Git.
