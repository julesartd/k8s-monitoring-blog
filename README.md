# k8s-monitoring-blog

Déploiement d'un blog WordPress sur Kubernetes avec une stack de monitoring complète (Prometheus + Grafana).

## Architecture

Deux namespaces distincts :

- **`blog`** — WordPress + MariaDB
- **`monitoring`** — Prometheus + Node Exporter + Grafana

```
k8s-monitoring-blog/
├── blog/
│   ├── mariadb-deployment.yaml
│   ├── mariadb-secret.yaml
│   └── wordpress-deployment.yaml
└── monitoring/
    ├── prometheus-configmap.yaml
    ├── prometheus-deployment.yaml
    ├── node-exporter-deployment.yaml
    ├── grafana-datasource.yaml
    └── grafana-deployment.yaml
```

## Stack technique

| Composant | Rôle |
|---|---|
| Kubernetes | Orchestration (Deployments, DaemonSet, Services, ConfigMap, Secret) |
| WordPress | Application blog |
| MariaDB | Base de données relationnelle |
| Prometheus | Collecte de métriques (scrape toutes les 5s) |
| Node Exporter | Métriques système (CPU, mémoire, disque) via DaemonSet |
| Grafana | Visualisation des métriques, Prometheus pré-configuré comme datasource |

## Déploiement

```bash
# Namespace blog
kubectl apply -f blog/

# Namespace monitoring
kubectl apply -f monitoring/
```

## Accès aux services

| Service | NodePort |
|---|---|
| WordPress | 31000 |
| Node Exporter | 30100 |
| Grafana | 30300 |

## Prérequis

- Cluster Kubernetes opérationnel
- `kubectl` configuré
