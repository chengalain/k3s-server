# k3s_server

Installe et configure le nœud control-plane (server) du cluster k3s.

## Ce que fait le rôle

- Déploie `/etc/rancher/k3s/config.yaml` (mode kubeconfig, etc.) puis installe
  k3s en mode server si le binaire n'est pas déjà présent.
- Attend la génération du `node-token`, le lit et le stocke dans le fact
  `k3s_node_token` — consommé par le rôle [`k3s_agent`](https://gitlab.com/homelab1764835/k3s-agent)
  pour rejoindre le cluster.
- Rapatrie le kubeconfig admin en local (`~/.kube/config` par défaut) et
  réécrit `127.0.0.1` par l'IP réelle du control-plane.

## Prérequis / points d'attention

- ⚠️ Doit tourner **avant** `k3s_agent`, dans le **même run** `ansible-playbook`.
  `k3s_node_token` est un fact en mémoire (pas persisté sur disque) : un
  `--limit workers` sans repasser sur le control-plane échouera côté agent.
- Un seul nœud du groupe `control_plane` est supporté (pas de HA multi-server
  pour l'instant).

## Variables principales

Voir [`defaults/main.yml`](defaults/main.yml) pour la liste complète.

| Variable                     | Défaut               | Description                                                       |
| ----------------------------- | --------------------- | ------------------------------------------------------------------ |
| `k3s_version`                 | `""` (dernière stable) | À pin dans `group_vars/all.yml` pour garder server/agent alignés |
| `k3s_kubeconfig_mode`         | `"644"`                | Permissions du kubeconfig généré sur le nœud                    |
| `k3s_local_kubeconfig_dest`   | `~/.kube/config`       | Où le kubeconfig admin est rapatrié en local                    |

## Exemple

```yaml
- hosts: control_plane
  roles:
    - k3s_server
```
