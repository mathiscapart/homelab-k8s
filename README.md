# K8S HomeLab

## Déploiement

Chaque composant a son `kustomization.yaml` (le namespace est créé en premier) :

```bash
kubectl apply -k infrastructure/network/cloudflared/
kubectl apply -k app/yopass/
kubectl apply -k app/vault/
kubectl apply -k app/portfolio/
kubectl apply -k app/piloti-bellaing/
```

## Secrets

Les fichiers `secret.yaml` sont exclus par `.gitignore` : ils ne sont jamais commités.
Sur un clone neuf, il faut les recréer à la main avant le `kubectl apply -k`,
sinon Kustomize échoue sur le fichier manquant.

### cloudflared

`infrastructure/network/cloudflared/secret.yaml` — token du tunnel
(dashboard Cloudflare : Zero Trust → Networks → Tunnels) :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: tunnel-token
  namespace: cloudflared
stringData:
  token: <TOKEN_DU_TUNNEL>
```

### vaultwarden

`app/vault/secret.yaml` — token de la page `/admin` :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: vaultwarden
  namespace: vaultwarden
stringData:
  admin-token: <ADMIN_TOKEN>
```

### piloti-bellaing

`app/piloti-bellaing/secret.yaml` — reprendre les valeurs du `.env.production`
de Piloti sur THINK 01. Les mêmes, pas des nouvelles : changer
`BETTER_AUTH_SECRET` déconnecte tout le monde, changer la paire VAPID invalide
les abonnements push.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: piloti
  namespace: piloti-bellaing
stringData:
  better-auth-secret: <BETTER_AUTH_SECRET>
  resend-api-key: <RESEND_API_KEY>
  vapid-public-key: <VAPID_PUBLIC_KEY>
  vapid-private-key: <VAPID_PRIVATE_KEY>
```

## Exposition des apps

Le tunnel est géré depuis le dashboard Cloudflare : les routes ne sont pas dans
ce repo. Chaque app expose un Service ClusterIP, et un *Public Hostname* du
tunnel pointe vers `http://<service>.<namespace>.svc.cluster.local:<port>`.

| Hostname | Service |
|---|---|
| `yopass.<domaine>` | `http://yopass.yopass.svc.cluster.local:1337` |
| `vault.<domaine>` | `http://vaultwarden.vaultwarden.svc.cluster.local:80` |
| `mathiscapart.xyz` | `http://traefik.kube-system.svc.cluster.local:80` |
| `bonne-esperance-bellaing.piloti-app.fr` | `http://traefik.kube-system.svc.cluster.local:80` |

### Portfolio (via Traefik)

Le portfolio a besoin d'un routage par chemin, donc il passe par Traefik
(`app/portfolio/ingressroute.yaml`) :

- `/api/*` → API native sur le PC du GPU (`192.168.1.75:8000`, hors cluster),
  préfixe `/api` retiré, rate-limit par visiteur (`Cf-Connecting-Ip`) ;
- le reste → front statique (`portfolio-front`).

PC du GPU éteint → `/api` répond 502 et le front affiche l'IA hors ligne.

### Piloti — Bonne Espérance de Bellaing (via Traefik)

Repris du déploiement docker compose de THINK 01 (`/opt/docker/piloti`).
L'IngressRoute réapplique les middlewares d'origine (`security-headers`,
`rate-limit` par `Cf-Connecting-Ip`). Le hostname est à retirer du tunnel de
THINK 01 au moment où on l'ajoute à celui du cluster.

**Images.** `piloti` et `piloti-migrate` sont construites localement et ne sont
publiées sur aucun registre : on les importe dans le containerd de k3s
(`imagePullPolicy: Never`, cluster mono-nœud) depuis le backup de THINK 01 :

```bash
docker load < images-piloti.tar.gz
docker tag piloti:latest  piloti:0.4.0
docker tag piloti:migrate piloti-migrate:0.4.0
docker save piloti:0.4.0 piloti-migrate:0.4.0 | ssh THINK-03 sudo k3s ctr images import -
```

**Restauration des données** (base SQLite + uploads, depuis
`volume-piloti-data.tar.gz` et `volume-piloti-uploads.tar.gz`) :

```bash
kubectl apply -k app/piloti-bellaing/
kubectl -n piloti-bellaing scale deploy/piloti --replicas=0
kubectl -n piloti-bellaing apply -f - <<'POD'
apiVersion: v1
kind: Pod
metadata:
  name: restore
spec:
  containers:
    - name: restore
      image: alpine:3.21
      command: ["sleep", "3600"]
      volumeMounts:
        - { name: data, mountPath: /data }
        - { name: uploads, mountPath: /uploads }
  volumes:
    - { name: data, persistentVolumeClaim: { claimName: piloti-data } }
    - { name: uploads, persistentVolumeClaim: { claimName: piloti-uploads } }
POD
kubectl -n piloti-bellaing wait --for=condition=Ready pod/restore
kubectl -n piloti-bellaing exec -i restore -- sh -c 'rm -rf /data/* && tar xzf - -C /data' < volume-piloti-data.tar.gz
kubectl -n piloti-bellaing exec -i restore -- sh -c 'tar xzf - -C /uploads' < volume-piloti-uploads.tar.gz
kubectl -n piloti-bellaing exec restore -- chown -R 1001:1001 /data /uploads
kubectl -n piloti-bellaing delete pod restore
kubectl -n piloti-bellaing scale deploy/piloti --replicas=1
```
