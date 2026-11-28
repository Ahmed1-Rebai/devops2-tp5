# TP5 — Réponses

**Nom Prénom :** Ahmed Rebai

> Répondez sous chaque question. Si vous avez utilisé `scripts/rattrapage.sh`, indiquez ici pour quelle(s) partie(s) : Aucun script de rattrapage utilisé.

## Partie 1 — Intégration continue

**Q1.** Mettez en correspondance le job Jenkins `site-cours-ci` de la séance 6 et `ci.yml` : qu'est-ce qui remplace *Provide Node & npm*, l'étape shell, la publication JUnit ? Qui fournit la machine qui exécute le job ?

- *Provide Node & npm* est remplacé par l'action `actions/setup-node@v7` (avec `node-version: 22` et `cache: npm`).
- L'étape shell est remplacée par les étapes `run:` (`npm ci`, `npm run lint`, `npm run test:unit`), lancées directement dans `frontend/` grâce à `defaults.run.working-directory`.
- Pour la publication JUnit, on n'a pas besoin de générer puis archiver un fichier XML comme dans Jenkins : Vitest détecte qu'il tourne dans GitHub Actions et publie directement les erreurs sous forme d'**annotations** dans le résumé du run (avec le fichier et le numéro de ligne du test en échec, ici `frontend/tests/unit/cours.test.ts#L69`).
- La machine d'exécution (*runner*) est fournie et gérée par **GitHub** (`runs-on: ubuntu-latest`) : c'est une VM neuve allouée à la demande pour le job puis détruite à la fin, contrairement à Jenkins où il faut maintenir son propre serveur/agent.

**Q2.** À quoi sert `cache: npm` ? Pourquoi `npm ci` et pas `npm install` en intégration continue ?

`cache: npm` permet de conserver le cache des paquets npm d'un run à l'autre (indexé sur le hash de `frontend/package-lock.json`). Comme le runner part de zéro à chaque exécution, ça évite de retélécharger toutes les dépendances depuis Internet et réduit nettement le temps du job (environ 1 min au premier run, puis ~20-25 s ensuite).

En CI, on utilise `npm ci` plutôt que `npm install` parce qu'il installe strictement les versions figées dans `package-lock.json` sans jamais modifier le lockfile, repart d'un `node_modules` propre et échoue immédiatement si `package.json` et `package-lock.json` ne sont pas cohérents. On garantit ainsi des builds reproductibles.

**Q3.** Le run rouge est apparu *après* le push. Que faudrait-il configurer sur GitHub pour qu'un code rouge ne puisse jamais arriver sur `main` ?

Il faut ajouter une **règle de protection de branche** (*Branch protection rule* ou *Ruleset*) sur `main` :
- interdire le push direct sur `main` en imposant le passage par une **Pull Request** ;
- activer **Require status checks to pass before merging** en exigeant que le check `tests` du workflow `CI` soit vert.

Comme `ci.yml` se déclenche aussi sur `pull_request`, GitHub lance les tests avant le merge et empêche de fusionner un commit rouge dans `main`.

## Partie 2 — Kubernetes

**Q4.** Deployment ou Service : lequel crée les pods, lequel leur donne une adresse ? Pourquoi le front joint-il `http://strapi:1337` et pas l'IP d'un pod ?

C'est le **Deployment** qui crée et maintient les pods (via un ReplicaSet) pour garder en permanence le nombre de répliques demandé. C'est le **Service** qui leur donne une adresse IP fixe, un nom DNS stable (`strapi:1337`) et répartit le trafic vers les pods qui portent le bon label (`selector: app: strapi`).

Le front utilise `http://strapi:1337` et pas l'IP d'un pod parce que les pods sont éphémères : dès qu'un pod crashe, est supprimé ou est remplacé lors d'une mise à jour, il change d'adresse IP (et un service peut aussi avoir plusieurs pods derrière lui). Le Service absorbe ces changements et reste toujours joignable au même nom DNS.

**Q5.** Qu'avez-vous observé au démarrage de Strapi, sans `depends_on` ? Pourquoi cela finit-il par fonctionner ? À quoi sert la `readinessProbe` ?

Au premier démarrage, Strapi s'est lancé avant que PostgreSQL ne soit prêt : le pod est passé en `Error` puis `CrashLoopBackOff` et a redémarré plusieurs fois (`RESTARTS = 4`). Ça finit par fonctionner tout seul parce que Kubernetes relance automatiquement les conteneurs en échec (avec un délai progressif) ; dès que `postgres-0` est passé `1/1 Running`, le redémarrage suivant de Strapi a pu se connecter à la base, exécuter le seed des 6 cours et rester en vie.

La `readinessProbe` (`GET /_health` sur le port 1337) sert à indiquer à Kubernetes quand le conteneur est réellement prêt à traiter des requêtes. Tant qu'elle ne répond pas `2xx`, le pod reste à `0/1` et le Service ne lui envoie aucun trafic (et lors d'un déploiement, Kubernetes attend qu'elle passe avant de supprimer les anciens pods).

**Q6.** Après `kubectl delete pod` sur un pod du front, puis sur `postgres-0`, que s'est-il passé ? Pourquoi les cours ont-ils survécu ?

- En supprimant un pod du front (`Deployment`), Kubernetes en a immédiatement créé un autre avec un nouveau nom généré aléatoirement (`front-c9495dcdc-qhk45` remplacé par `front-c9495dcdc-h2qmd`) pour maintenir les 2 répliques.
- En supprimant `postgres-0` (`StatefulSet`), Kubernetes l'a recréé avec exactement la même identité (`postgres-0`) et lui a rattaché son même volume persistant (`PVC` `pgdata-postgres-0`).

Les 6 cours ont survécu parce que les données PostgreSQL sont stockées sur ce **PersistentVolumeClaim**, indépendant de la durée de vie du pod, et non dans le système de fichiers éphémère du conteneur.

**Q7.** Le Secret est-il chiffré (`kubectl -n cours get secret cours-secrets -o yaml`) ? Quel est le risque d'un Secret commité dans un dépôt public ? Citez une solution.

Non, un Secret Kubernetes n'est **pas chiffré** : les valeurs sous `data:` sont juste encodées en **Base64** (par exemple `c3RyYXBpLXRwMi1wZw==` redonne immédiatement `strapi-tp2-pg` avec `base64 -d`), et `k8s/secret.yaml` lui-même écrit `stringData` en clair.

Le risque de commiter un vrai Secret dans un dépôt public est que n'importe qui (notamment des bots qui scannent GitHub en continu) peut récupérer les mots de passe ou jetons et compromettre la base ou l'application — même après un commit de suppression, la valeur reste dans l'historique Git.

Comme solution en GitOps, on peut utiliser **Sealed Secrets** (on commite un secret chiffré avec la clé publique du cluster que seul le contrôleur dans le cluster peut déchiffrer), **External Secrets Operator** branché sur un gestionnaire de secrets externe (HashiCorp Vault, AWS Secrets Manager…), ou **SOPS**.

## Partie 3 — GitOps

**Q8.** Push ou pull : qui applique les manifests sur le cluster ? Pourquoi la CI n'a-t-elle besoin d'aucun accès au cluster, ni votre poste d'aucune connexion entrante ?

C'est un modèle **pull** : c'est **Argo CD**, installé à l'intérieur du cluster, qui vient lire le dépôt Git et applique les manifests lui-même.

Du coup, la CI (`release.yml`) n'a besoin d'aucun identifiant ni kubeconfig vers le cluster : elle se contente de pousser l'image et de commiter la nouvelle version dans Git. Et comme c'est Argo CD qui ouvre des connexions **sortantes** en HTTPS vers GitHub pour vérifier le dépôt, notre poste (minikube derrière le pare-feu/NAT) n'a besoin d'aucune connexion entrante ni d'exposer le cluster sur Internet.

**Q9.** Après `kubectl scale … --replicas=3`, que s'est-il passé ? Dans quel cas `selfHeal` est-il précieux, dans quel cas est-il gênant ?

Un 3e pod `front` a brièvement commencé à démarrer (`ContainerCreating`), puis en quelques secondes Argo CD a détecté l'écart (`Synced -> OutOfSync` sur `Deployment/front`), déclenché une synchronisation automatique et ramené le Deployment à **2 répliques** comme écrit dans Git.

- `selfHeal` est très utile contre la **dérive de configuration** (*configuration drift*) : aucune modification manuelle oubliée ne survit en production, et si une ressource (comme un Service) est supprimée par erreur, Argo CD la recrée tout seul.
- Il peut en revanche être gênant lors d'un **dépannage d'urgence** (impossible de scaler ou modifier temporairement une ressource à la main sans désactiver l'auto-sync, sinon Argo CD annule le changement aussitôt) ou si un autre outil dans le cluster modifie le même champ, par exemple un **HPA** (HorizontalPodAutoscaler) qui ajuste `replicas` dynamiquement.

**Q10.** Pourquoi a-t-on réglé l'intervalle de lecture de Git à 30 s ? Comment Argo CD serait-il prévenu d'un commit en entreprise ?

Par défaut, Argo CD ne vérifie Git que toutes les **3 minutes**. Comme notre minikube est local et injoignable depuis GitHub, il n'y a pas de notification push possible : passer `timeout.reconciliation` à 30 s évite d'attendre 3 minutes à chaque commit pendant le TP.

En entreprise, Argo CD est joignable par la forge Git (GitHub, GitLab…) et on configure un **webhook** : à chaque push sur la branche suivie, la forge appelle directement l'endpoint `/api/webhook` d'Argo CD, qui synchronise immédiatement sans attendre le polling.

## Partie 4 — Release de bout en bout

**Q11.** Après le push du nouveau titre sans tag, pourquoi le site n'a-t-il pas changé ? Distinguez intégration continue, livraison continue et déploiement continu.

Le site n'a pas changé parce que le push sur `main` n'a déclenché que `ci.yml` (lint et tests). Le workflow `release.yml` ne tourne que sur un tag `v*.*.*` : aucune nouvelle image n'a été construite ni poussée sur GHCR, et `k8s/kustomization.yaml` référençait toujours l'image `0.2.0`.

- **Intégration continue (CI)** : chaque changement poussé sur le dépôt est automatiquement vérifié (lint, compilation, tests) pour détecter les bugs très tôt.
- **Livraison continue (Continuous Delivery)** : le logiciel est automatiquement testé et empaqueté pour être prêt à être livré à tout moment, mais la mise en production reste déclenchée volontairement par un humain (ici en posant un tag `v0.3.0`).
- **Déploiement continu (Continuous Deployment)** : chaque modification qui passe tous les tests est déployée automatiquement en production sans aucune action manuelle.

**Q12.** Décrivez la chaîne qui va du tag `v0.3.0` aux nouveaux pods en citant chaque job et qui fait quoi. Pourquoi le commit du bot ne relance-t-il aucun workflow ?

1. Le développeur pousse le tag `v0.3.0`, ce qui déclenche le workflow `Release` dans GitHub Actions.
2. **Job `ci`** (GitHub Actions, via `ci.yml`) : lance `npm ci`, `npm run lint` et `npm run test:unit` sur `frontend/`.
3. **Job `image`** (GitHub Actions, `needs: ci`) : construit le nom `ghcr.io/ahmed1-rebai/cours-front:0.3.0`, s'authentifie sur `ghcr.io` avec `GITHUB_TOKEN`, build le stage `runner` du Dockerfile et pousse l'image sur GHCR.
4. **Job `livrer`** (GitHub Actions, `needs: image`) : met à jour la référence d'image dans `k8s/kustomization.yaml` avec `kustomize edit set image`, puis `github-actions[bot]` commite (`Livre ghcr.io/ahmed1-rebai/cours-front:0.3.0`) et pousse sur `main`.
5. **Argo CD** (dans minikube) : détecte ce nouveau commit dans `k8s/` lors de son cycle de 30 s et applique le Deployment mis à jour.
6. **Kubernetes** : télécharge la nouvelle image `0.3.0` depuis GHCR et remplace les pods du front un par un (*rolling update*) en attendant la `readinessProbe` de chaque nouveau pod.

Le commit du bot ne relance aucun workflow parce que **GitHub Actions ne déclenche pas de nouveaux workflows sur les pushes effectués avec le `GITHUB_TOKEN` par défaut**, justement pour éviter les boucles infinies.

**Q13.** `v0.3.1` : quel job a échoué, lesquels ont été ignorés ? Pourquoi le cluster n'a-t-il pas bougé ?

Le job **`ci`** (`ci / tests`) a échoué à cause du test unitaire cassé sur `sortBySession`. Les jobs **`image`** et **`livrer`** ont donc été **ignorés** (*skipped*) grâce aux dépendances `needs: ci` et `needs: image`.

Le cluster n'a pas bougé parce qu'aucune image `0.3.1` n'a été construite ni publiée, et `k8s/kustomization.yaml` n'a pas été modifié dans Git : l'état voulu suivi par Argo CD est donc resté sur `0.3.0`.

**Q14.** Rollback par `git revert` ou par le bouton *Rollback* d'Argo CD : pourquoi Git ? Que montre `git log --oneline k8s/kustomization.yaml` ?

On utilise `git revert` parce qu'en GitOps, **Git est la seule source de vérité**. Le bouton *Rollback* d'Argo CD ne touche qu'au cluster sans modifier Git : avec l'auto-sync activé, Argo CD le refuse (et sinon il réappliquerait la version encore présente dans Git quelques secondes plus tard). Avec `git revert`, le retour en arrière est versionné, auditable et automatiquement déployé par Argo CD.

Résultat de `git log --oneline k8s/kustomization.yaml` :

```text
06c914d Revert "Livre ghcr.io/ahmed1-rebai/cours-front:0.3.0"
cf64b8c Livre ghcr.io/ahmed1-rebai/cours-front:0.3.0
68eccd8 Déploie le front sur Kubernetes
309d1e5 TP5 — CI/CD, GitOps et Kubernetes : dépôt de départ
```

Cet historique retrace directement toutes les versions livrées et le retour arrière sur `k8s/kustomization.yaml`.

**Q15.** Pourquoi `ImagePullBackOff` quand le package est privé ? Comment déployer depuis un registre privé ?

Quand le package GHCR est privé, kubelet essaie de télécharger l'image sans identifiant et le registre refuse l'accès (`401 Unauthorized` / `denied`). Kubernetes réessaie avec un délai croissant et affiche le pod en `ImagePullBackOff`.

Pour tirer depuis un registre privé, il faut créer un Secret Kubernetes de type `kubernetes.io/dockerconfigjson` contenant les identifiants du registre (par exemple un token GitHub avec le droit `read:packages`), puis le déclarer dans le Deployment (ou dans le ServiceAccount du namespace) via **`imagePullSecrets`**.

## Partie 5 — Synthèse

**Q16.** Comparez la séance 6 et ce TP (Jenkins / GitHub Actions, Ansible / Argo CD, Compose / Kubernetes, Nexus / GHCR) : un avantage de chaque côté. Kustomize ou Helm : lequel pour votre application, lequel pour installer Argo CD, et pourquoi ?

- **Jenkins vs GitHub Actions :**
  - *Jenkins* : auto-hébergé, contrôle complet sur l'infrastructure et les plugins, pratique dans un réseau privé sans dépendre d'un cloud tiers.
  - *GitHub Actions* : rien à installer ni maintenir, workflows versionnés en YAML dans le dépôt et intégration directe avec les PR, tags et checks GitHub.
- **Ansible vs Argo CD :**
  - *Ansible* : très polyvalent, il sait configurer n'importe quel serveur/VM (OS, paquets, pare-feu, Docker…), pas uniquement Kubernetes.
  - *Argo CD* : fonctionne en pull continu depuis Git, corrige automatiquement toute dérive (`selfHeal`) et évite de donner des accès cluster à la CI.
- **Docker Compose vs Kubernetes :**
  - *Docker Compose* : beaucoup plus simple, léger et rapide à écrire pour du dev local ou une petite stack sur une seule machine.
  - *Kubernetes* : gère nativement plusieurs répliques, le redémarrage automatique, les *rolling updates* sans coupure, les probes et le passage à l'échelle sur plusieurs nœuds.
- **Nexus vs GHCR :**
  - *Nexus* : hébergé en interne, supporte plusieurs écosystèmes (npm, Maven, Docker…) et fait proxy/cache local même si Internet tombe.
  - *GHCR* : disponible immédiatement sans serveur à administrer et authentifié nativement depuis GitHub Actions avec `GITHUB_TOKEN`.

- **Kustomize vs Helm :**
  - Pour **notre application**, **Kustomize** est le meilleur choix : nos manifests restent du YAML Kubernetes standard, faciles à relire et à adapter par environnement (`dev`/`prod`) ou à patcher en CI (`kustomize edit set image`) sans syntaxe de templates.
  - Pour **installer Argo CD** (un outil tiers complet), **Helm** est plus adapté : on s'appuie sur le chart officiel maintenu par le projet, avec un simple fichier `values.yaml` pour activer ou régler ses options (HA, Ingress, RBAC…) et faciliter les montées de version.

**Q17.** Les tests E2E Playwright ne font pas partie de la chaîne. Où les placeriez-vous dans une chaîne GitOps ?

Les tests E2E Playwright ont besoin de toute l'application déployée (front + Strapi + PostgreSQL) et sont beaucoup plus lents que les tests unitaires, donc ils ne doivent pas ralentir chaque push dans `ci.yml`.

Dans une chaîne GitOps, je les placerais **sur un environnement de préproduction (*staging*)**, juste après la livraison de la nouvelle image en staging :
1. Le pipeline met à jour l'overlay `staging` dans Git et Argo CD déploie la nouvelle version sur le cluster/namespace de staging.
2. Une fois le déploiement sain, les tests Playwright tournent contre l'URL réelle de staging (soit via un hook `PostSync` d'Argo CD, soit via un job dédié déclenché après le sync).
3. Si tous les tests E2E passent au vert, on promeut exactement la même image (même tag/digest) vers l'overlay `prod` via un commit ou une Pull Request Git, et Argo CD la déploie en production.
