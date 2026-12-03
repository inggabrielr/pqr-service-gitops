# pqr-service-gitops

Configuración de despliegue de [pqr-service](https://github.com/inggabrielr/pqr-service) (GitOps).
Argo CD despliega en el clúster lo que define este repositorio.

```
charts/pqr-service/        chart de Helm (valores por defecto en values.yaml)
environments/dev/          overrides de dev  (tag actualizado por el CI)
environments/prod/         overrides de prod (tag actualizado con aprobación manual)
```
