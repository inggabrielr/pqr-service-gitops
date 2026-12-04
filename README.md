# pqr-service-gitops

Configuración de despliegue (CD) de [pqr-service](https://github.com/inggabrielr/pqr-service) con **GitOps**:
Argo CD despliega en Kubernetes exactamente lo que define este repositorio.

Taller CI/CD – Maestría en Arquitectura de Software, Universidad de La Sabana.

## Cómo funciona

```
pqr-service (código + CI)                    pqr-service-gitops (este repo)              Clúster Kubernetes
─────────────────────────                    ───────────────────────────────              ──────────────────
merge a main → CI valida y publica     ───►  environments/<ambiente>/values.yaml   ◄───   Argo CD lee Git y
ghcr.io/inggabrielr/pqr-service:<sha>        (image.tag = <sha>)                          sincroniza el clúster
```

- **Pull, no push:** el CI nunca ejecuta `kubectl`; Argo CD, dentro del clúster, jala los cambios desde Git.
- **Git es la única verdad:** un cambio manual en el clúster se revierte solo (`selfHeal`).
- **Agnóstico a la nube:** el mismo chart y las mismas Applications sirven en local, DigitalOcean o GCP.

## Estructura

```
bootstrap/argocd/        instalación de Argo CD como código (versión fijada + configuración)
charts/pqr-service/      chart de Helm: plantillas y valores por defecto
environments/dev/        overrides del ambiente dev
environments/prod/       overrides del ambiente prod
apps/                    Applications de Argo CD (qué desplegar, dónde y cómo)
docs/                    guías paso a paso
```

| Carpeta | Cambia cuando… | Quién la cambia |
|---|---|---|
| `bootstrap/` | Se actualiza Argo CD | Una persona, con commit |
| `charts/` | Cambia *cómo* se despliega (sondas, recursos, plantillas) | Una persona, con commit |
| `environments/dev/` | Hay una imagen nueva | El CI de pqr-service (pendiente) |
| `environments/prod/` | Se aprueba una promoción | Workflow con aprobación manual (pendiente) |
| `apps/` | Se agrega un ambiente o un servicio | Una persona, con commit |

## Guías

| # | Documento | Contenido |
|---|---|---|
| 1 | [Conceptos](docs/01-conceptos.md) | Helm, Argo CD, contextos de kubectl, clústeres vs ambientes |
| 2 | [Guía local](docs/02-guia-local.md) | Paso a paso en el clúster local (Colima) |
| 3 | [Clúster del equipo](docs/03-cluster-equipo.md) | Uso del clúster compartido en DigitalOcean |
| 4 | [Problemas y soluciones](docs/04-problemas-y-soluciones.md) | Errores encontrados y cómo se resolvieron |

## Inicio rápido

Requisitos: `kubectl`, `helm` y un clúster con el contexto de kubectl apuntando a él.

Confirmar a qué clúster apunta kubectl:

```bash
kubectl config current-context
```

Instalar Argo CD (solo en clústeres donde no exista;):

```bash
./bootstrap/argocd/install.sh
```

Entregar la Application de dev a Argo CD:

```bash
kubectl apply -f apps/pqr-service-dev.yaml
```

Abrir un túnel al servicio desplegado:

```bash
kubectl port-forward -n pqr-dev service/pqr-service 8080:80
```

Probar el endpoint (en otra terminal):

```bash
curl http://localhost:8080/pqr/PQR-1
```

El detalle de cada comando está en la [guía local](docs/02-guia-local.md).

## Versiones

| Componente | Versión |
|---|---|
| Argo CD | v3.6.4 (chart `argo/argo-cd` 10.20.4) |
| Helm | 3.x |
| Imagen | `ghcr.io/inggabrielr/pqr-service:<sha del commit>` |
| Clúster local | Colima + k3s (4 CPU, 8 GB) |

## Estado

| Componente | Estado |
|---|---|
| Chart de Helm con overrides dev/prod | ✅ |
| Argo CD instalado como código | ✅ |
| Application de dev (sincronización automática) | ✅ |
| Application de prod | ⏳ |
| CI actualiza `image.tag` de dev | ⏳ |
| Promoción a prod con aprobación manual | ⏳ |
| Prometheus + Grafana | ⏳ |

## Seguridad

Nunca subir kubeconfigs, tokens ni contraseñas a este repositorio. El `.gitignore` bloquea los kubeconfig más comunes.
