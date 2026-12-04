# 04 – Problemas y soluciones

| # | Problema | Causa | Solución |
|---|---|---|---|
| P1 | Pod en `CrashLoopBackOff` con estado `OOMKilled` | Límite de 256 Mi insuficiente para la JVM: el heap (calculado por `run-java.sh` como % del límite) más la memoria fuera del heap superaban el límite | Límite de memoria a 512 Mi (prod 768 Mi) y `JAVA_MAX_MEM_RATIO: "50"` |
| P2 | `helm list -n argocd` vacío | Argo CD no estaba instalado en el clúster del contexto actual (o fue instalado sin Helm, como en `team5`) | Revisar `kubectl config current-context` y `kubectl get pods -n argocd`; instalar con `bootstrap/argocd/install.sh` |
| P3 | `tail: #: No such file or directory` al pegar comandos | zsh no acepta comentarios `#` en comandos interactivos por defecto | `setopt interactivecomments` en `~/.zshrc`, o pegar comandos sin comentarios |
| P4 | Advertencia "La conexión no es privada" en `https://localhost:8081` | Argo CD usa un certificado autofirmado | Esperado en local: **Avanzado → Continuar** |
| P5 | Kubeconfig con token de DigitalOcean compartido por chat | El kubeconfig de DigitalOcean incluye un token de API de la cuenta | Revocar el token expuesto; acceso individual por integrante; `.gitignore` bloquea kubeconfigs |
| P6 | El `curl` responde, pero desde el clúster equivocado | El `port-forward` abierto antes de cambiar de contexto sigue apuntando al clúster original | Cerrar los túneles (`Ctrl+C`) al cambiar de clúster, o usar otro puerto local |
| P7 | No se conoce el usuario ni la contraseña de Argo CD en el clúster del equipo | Argo CD instalado por otro integrante | Usuario `admin` (sin `accounts` en `argocd-cm`); contraseña en `argocd-initial-admin-secret` o con el administrador |

## Diagnóstico general

Ver detalle y eventos de un pod (sección **Events** y **Last State**):

```bash
kubectl describe pod -n pqr-dev -l app.kubernetes.io/name=pqr-service
```

Ver los logs de la aplicación:

```bash
kubectl logs -n pqr-dev deployment/pqr-service
```

Ver los logs del contenedor anterior a un reinicio:

```bash
kubectl logs -n pqr-dev deployment/pqr-service --previous
```

Ver el estado y los mensajes de las Applications:

```bash
kubectl get applications -n argocd
```

| Estado del pod | Causa probable |
|---|---|
| `ImagePullBackOff` | Paquete de GHCR privado o tag inexistente |
| `CreateContainerConfigError` | Error de configuración (`securityContext`, variables) |
| `CrashLoopBackOff` | La aplicación se cae o la `liveness` falla al arrancar |
| `OOMKilled` | Se superó el límite de memoria |
