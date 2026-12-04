# 03 – Clúster del equipo (DigitalOcean)

Clúster compartido para pruebas y entregas. **Argo CD ya está instalado: no se reinstala.**

## Reglas

| Regla | Motivo |
|---|---|
| No ejecutar `bootstrap/argocd/install.sh` en este clúster | Cambiaría la configuración de Argo CD que usa el resto del equipo |
| Namespaces con prefijo `pqr-` (`pqr-dev`, `pqr-prod`) | No chocar con los de otros integrantes |
| Nunca subir el kubeconfig a un repositorio | Contiene una credencial de la cuenta de DigitalOcean |
| Revisar el contexto antes de cada `apply` | Evitar desplegar en el clúster equivocado |

## 1. Configurar el acceso

Cada integrante recibe un kubeconfig. Crear una carpeta para kubeconfigs, fuera de cualquier repo:

```bash
mkdir -p ~/.kube/clusters
```

Mover el archivo recibido a esa carpeta:

```bash
mv ~/Downloads/arqsoft-team5-kubeconfig.yaml ~/.kube/clusters/arqsoft-team5.yaml
```

Restringir la lectura al propio usuario:

```bash
chmod 600 ~/.kube/clusters/arqsoft-team5.yaml
```

Respaldar el kubeconfig actual:

```bash
cp ~/.kube/config ~/.kube/config.backup
```

Combinar el kubeconfig local con el del equipo en un solo archivo:

```bash
KUBECONFIG=~/.kube/config:~/.kube/clusters/arqsoft-team5.yaml kubectl config view --flatten > /tmp/kubeconfig-combinado
```

Reemplazar el kubeconfig y restringir permisos:

```bash
mv /tmp/kubeconfig-combinado ~/.kube/config && chmod 600 ~/.kube/config
```

Renombrar el contexto del equipo a un nombre corto:

```bash
kubectl config rename-context do-nyc1-arqsoft-team5 team5
```

Listar los contextos (el `*` marca el actual):

```bash
kubectl config get-contexts
```

## 2. Cambiar de clúster

Apuntar al clúster del equipo:

```bash
kubectl config use-context team5
```

Volver al clúster local:

```bash
kubectl config use-context colima
```

## 3. Verificar el clúster del equipo

Ver los nodos (2 nodos `Ready`):

```bash
kubectl get nodes
```

Ver Argo CD (7 pods `Running`, instalación del equipo):

```bash
kubectl get pods -n argocd
```

Ver los namespaces existentes antes de crear los propios:

```bash
kubectl get namespaces
```

## 4. Desplegar

Las Applications son las mismas que en local. Confirmar el contexto (debe ser `team5`):

```bash
kubectl config current-context
```

Entregar la Application de dev al Argo CD del equipo:

```bash
kubectl apply -f apps/pqr-service-dev.yaml
```

> La contraseña de Argo CD del equipo la administra quien lo instaló.

## Pendiente

- Exponer el servicio sin túnel (Ingress o Service `LoadBalancer`).
- Acceso individual por integrante en lugar de un kubeconfig compartido.
