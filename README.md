# K8S HomeLab

## Déploiement

Chaque composant a son `kustomization.yaml` (le namespace est créé en premier) :

```bash
kubectl apply -k infrastructure/network/cloudflared/
kubectl apply -k app/yopass/
kubectl apply -k app/vault/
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
