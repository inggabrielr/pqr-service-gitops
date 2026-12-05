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

## ⚠️ Pasos manuales (una sola vez por clúster)

> [!IMPORTANT]
> Todo el despliegue es automático **excepto dos pasos**, que se ejecutan a mano **una sola vez** en cada clúster nuevo.
> Después de ellos, ningún cambio se hace con `kubectl` ni `helm`: todo pasa por commits en este repositorio.

| # | Paso manual | Comando | Por qué es manual |
|---|---|---|---|
| **1** | **Instalar Argo CD** | `./bootstrap/argocd/install.sh` | Argo CD no puede instalarse a sí mismo: debe existir antes de poder desplegar algo (*bootstrap*) |
| **2** | **Entregar las Applications a Argo CD** | `kubectl apply -f apps/` | Argo CD solo vigila lo que se le registra; las Applications le dicen qué repo, chart, valores y namespace gestionar |

```
   MANUAL (una vez)                          AUTOMÁTICO (siempre)
┌───────────────────────┐   ┌───────────────────────┐   ┌──────────────────────────────────────────┐
│ 1. install.sh         │──►│ 2. kubectl apply apps/│──►│ commit en Git → Argo CD sincroniza solo  │
│    (instala Argo CD)  │   │    (registra dev/prod)│   │ cambio manual en el clúster → se revierte│
└───────────────────────┘   └───────────────────────┘   └──────────────────────────────────────────┘
```

| Clúster | Paso 1 | Paso 2 |
|---|---|---|
| Local (`colima`) | ✅ Sí | ✅ Sí |
| DigitalOcean (`team5`) | ❌ **No**: Argo CD ya lo instaló el equipo | ✅ Sí |
| GCP | ✅ Sí | ✅ Sí |

Antes de cada paso manual, confirmar el clúster de destino:

```bash
kubectl config current-context
```

> Estos pasos se pueden automatizar más adelante (por ejemplo, Terraform crea el clúster, instala Argo CD
> y registra las Applications). En este proyecto se mantienen manuales y documentados porque los clústeres
> se crean pocas veces.

## Estructura

```
bootstrap/argocd/        instalación de Argo CD como código (versión fijada + configuración)
charts/pqr-service/      chart de Helm: plantillas y valores por defecto
environments/dev/        overrides del ambiente dev
environments/prod/       overrides del ambiente prod
apps/                    Applications de Argo CD: pqr-service-dev.yaml y pqr-service-prod.yaml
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

Instalar Argo CD (solo en clústeres donde no exista; **no en `team5`**):

```bash
./bootstrap/argocd/install.sh
```


```bash
kubectl apply -f apps/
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

## Clústeres

| Clúster | Contexto | Argo CD | Uso |
|---|---|---|---|
| Local (Colima) | `colima` | Instalado con `bootstrap/argocd/install.sh` | Aprender y probar |
| DigitalOcean (equipo) | `team5` | Instalado por el equipo; **no se reinstala** | Pruebas y entrega |
| GCP | (pendiente) | `bootstrap/argocd/install.sh` | Prueba de portabilidad |

Las Applications de `apps/` son las mismas en todos los clústeres.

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
| Ciclo GitOps verificado (commit → sincronización, `selfHeal`) | ✅ |
| Application de prod (sincronización automática; la aprobación ocurre antes del commit) | ✅ |
| CI actualiza `image.tag` de dev | ⏳ |
| Promoción a prod con aprobación manual | ⏳ |
| Prometheus + Grafana | ⏳ |

## Seguridad

Nunca subir kubeconfigs, tokens ni contraseñas a este repositorio. El `.gitignore` bloquea los kubeconfig más comunes.

El CI de `pqr-service` escribe en este repositorio con una **deploy key** (*Settings → Deploy keys*),
limitada a este repositorio y usada solo para actualizar `environments/dev/values.yaml`.
