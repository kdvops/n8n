# n8n

# ==============================================
# n8n en Kubernetes (k3s)
# ✅ Opción A (recomendada): dominio raíz (https://n8n.tudominio.com)
# ✅ Opción B: subruta (https://tudominio.com/n8n)
# 
# Instrucciones rápidas:
#  1) Reemplaza TODOS los marcadores: kdvops.com, <TU_EMAIL>, <ISSUER>, <N8N_USER>, <N8N_PASS>, <N8N_ENCRYPTION_KEY>
#  2) Elige SOLO la sección de Ingress que usarás (A o B) y comenta la otra.
#  3) kubectl create ns n8n
#  4) kubectl -n n8n apply -f n8n.yaml
#  5) En Google Cloud - Authorized redirect URIs:
#     - A) https://n8n.kdvops.com/rest/oauth2-credential/callback
#     - B) https://kdvops.com/n8n/rest/oauth2-credential/callback
#  6) Conecta tus credenciales en n8n.
# ==============================================

---

kubectl create ns n8n
kubectl -n n8n apply -f n8n_manifest.yaml


## OAuth callbacks

Use the callback URL shown by the corresponding n8n OAuth credential. For this
deployment it normally follows this pattern:

```text
https://n8n.kdvops.com/rest/oauth2-credential/callback
```

## Credential handling

- Store TikTok, Instagram, Facebook and other provider credentials in n8n's
  encrypted credential store.
- Never commit client secrets, access tokens, node IDs or application keys.
- Kubernetes runtime secrets must be referenced through `Secret` or
  `SealedSecret` resources; do not place plaintext values in manifests or docs.
- Revoke and rotate any credential that has appeared in Git history before
  using it again.
