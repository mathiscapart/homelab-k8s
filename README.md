# K8S HomeLab

## Déploiement

Chaque composant a son `kustomization.yaml` (le namespace est créé en premier) :

```bash
kubectl apply -k infrastructure/network/cloudflared/
kubectl apply -k app/yopass/
kubectl apply -k app/vault/
kubectl apply -k app/portfolio/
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

## Exposition des apps

Le tunnel est géré depuis le dashboard Cloudflare : les routes ne sont pas dans
ce repo. Chaque app expose un Service ClusterIP, et un *Public Hostname* du
tunnel pointe vers `http://<service>.<namespace>.svc.cluster.local:<port>`.

| Hostname | Service |
|---|---|
| `yopass.<domaine>` | `http://yopass.yopass.svc.cluster.local:1337` |
| `vault.<domaine>` | `http://vaultwarden.vaultwarden.svc.cluster.local:80` |
| `mathiscapart.xyz` | `http://traefik.kube-system.svc.cluster.local:80` |

### Portfolio (via Traefik)

Le portfolio a besoin d'un routage par chemin, donc il passe par Traefik
(`app/portfolio/ingressroute.yaml`) :

- `/api/*` → API native sur le PC du GPU (`192.168.1.75:8000`, hors cluster),
  préfixe `/api` retiré, rate-limit par visiteur (`Cf-Connecting-Ip`) ;
- le reste → front statique (`portfolio-front`).

PC du GPU éteint → `/api` répond 502 et le front affiche l'IA hors ligne.
