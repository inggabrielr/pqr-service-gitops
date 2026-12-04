# 02 – Guía paso a paso en el clúster local

Despliegue completo de pqr-service con Argo CD en un clúster local (macOS + Colima).
Cada comando va precedido de lo que hace.

## 0. Requisitos

Instalar el cliente de Kubernetes:

```bash
brew install kubectl
```

Instalar Helm:

```bash
brew install helm
```

Instalar Colima (máquina virtual con Docker y Kubernetes):

```bash
brew install colima docker
```

Si la terminal es zsh, permitir comentarios `#` en los comandos pegados (opcional):

```bash
echo 'setopt interactivecomments' >> ~/.zshrc && source ~/.zshrc
```

## 1. Levantar el clúster local

Detener Colima si está corriendo (los recursos solo cambian con la máquina apagada):

```bash
colima stop
```

Arrancar Colima con Kubernetes (k3s), 4 CPU y 8 GB de memoria:

```bash
colima start --kubernetes --cpu 4 --memory 8
```

Confirmar que kubectl apunta al clúster local (debe decir `colima`):

```bash
kubectl config current-context
```

Confirmar que el nodo está `Ready`:

```bash
kubectl get nodes
```

## 2. Clonar el repositorio

Clonar el repo y entrar a su carpeta:

```bash
gh repo clone inggabrielr/pqr-service-gitops && cd pqr-service-gitops
```

## 3. Validar el chart (sin clúster)

Revisar sintaxis y buenas prácticas; esperado `0 chart(s) failed` (el `[INFO] icon is recommended` se ignora):

```bash
helm lint charts/pqr-service -f environments/dev/values.yaml
```

Generar el YAML final de dev y prod en archivos, sin desplegar:

```bash
helm template pqr-service charts/pqr-service -f environments/dev/values.yaml > /tmp/dev.yaml
```

```bash
helm template pqr-service charts/pqr-service -f environments/prod/values.yaml > /tmp/prod.yaml
```

Comparar dev y prod; solo deben cambiar réplicas, nivel de log y recursos:

```bash
code --diff /tmp/dev.yaml /tmp/prod.yaml
```

Comprobar que el tag es obligatorio; debe fallar con `image.tag es obligatorio`:

```bash
helm template pqr-service charts/pqr-service
```

> `helm lint` solo valida; el YAML generado lo muestra `helm template`.

## 4. Instalar Argo CD — 🖐️ PASO MANUAL 1 de 2

> [!IMPORTANT]
> Se ejecuta **una sola vez por clúster**. Argo CD no puede instalarse a sí mismo.

Confirmar el contexto (debe ser `colima`):

```bash
kubectl config current-context
```

Instalar Argo CD con la versión y configuración del repo; muestra el contexto y pide confirmación (`s`):

```bash
./bootstrap/argocd/install.sh
```

Verificar los 5 pods en `Running` (sin `dex-server` ni `notifications-controller`):

```bash
kubectl get pods -n argocd
```

Verificar la release (`argo-cd-10.20.4`, versión `v3.6.4`):

```bash
helm list -n argocd
```

## 5. Entrar a la interfaz de Argo CD

Leer la contraseña inicial del usuario `admin` (guardada en un Secret, en base64):

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Abrir un túnel al servidor de Argo CD en el puerto 8081 (la terminal queda ocupada):

```bash
kubectl port-forward service/argocd-server -n argocd 8081:443
```

Abrir `https://localhost:8081`, aceptar la advertencia del certificado autofirmado
(**Avanzado → Continuar**) e iniciar sesión con `admin` y la contraseña.

## 6. Desplegar pqr-service en dev y prod — 🖐️ PASO MANUAL 2 de 2

> [!IMPORTANT]
> Se ejecuta **una sola vez por clúster**. Después de este paso, todo cambio se hace con commits en Git
> y Argo CD lo aplica solo.

> Argo CD lee **GitHub**, no los archivos locales: todo cambio debe estar en `main` antes de aplicarlo.

Confirmar que no hay commits sin subir (no debe mostrar nada):

```bash
git log origin/main..main --oneline
```

Entregar las dos Applications a Argo CD (único `kubectl apply`; desde aquí Argo CD gestiona el despliegue):

```bash
kubectl apply -f apps/
```

Ver el estado; esperado `Synced` y `Healthy` en `pqr-service-dev` y `pqr-service-prod`:

```bash
kubectl get applications -n argocd
```

Ver los pods creados por Argo CD (dev: 1 réplica, prod: 2 réplicas):

```bash
kubectl get pods -n pqr-dev
```

```bash
kubectl get pods -n pqr-prod
```

En la interfaz, cada tarjeta muestra el árbol Application → Service, Deployment → ReplicaSet → Pod.

## 7. Consumir el servicio

En una terminal nueva, abrir un túnel al Service de dev en el puerto 8080:

```bash
kubectl port-forward -n pqr-dev service/pqr-service 8080:80
```

En otra terminal, llamar al endpoint:

```bash
curl http://localhost:8080/pqr/PQR-1
```

Revisar el health check de readiness:

```bash
curl http://localhost:8080/q/health/ready
```

| Terminal | Comando | Uso |
|---|---|---|
| 1 | `port-forward … argocd-server 8081:443` | Interfaz de Argo CD |
| 2 | `port-forward … pqr-service 8080:80` | Servicio |
| 3 | `curl …` | Pruebas |

Para probar prod, abrir el túnel a su Service en otro puerto (8090):

```bash
kubectl port-forward -n pqr-prod service/pqr-service 8090:80
```

```bash
curl http://localhost:8090/pqr/PQR-1
```

> Un `port-forward` queda ligado al clúster donde se abrió: cambiar de contexto no lo redirige.
> Cerrar los túneles con `Ctrl+C` antes de probar otro clúster.

## 8. Verificar el ciclo GitOps

**Commit → sincronización.** Cambiar `replicaCount` de 1 a 2 en `environments/dev/values.yaml` y subirlo:

```bash
git add environments/dev/values.yaml
```

```bash
git commit -m "Escalar dev a 2 réplicas para probar la sincronización de Argo CD"
```

```bash
git push
```

Argo CD revisa Git cada ~3 minutos (botón **Refresh** en la interfaz para forzarlo). Observar el segundo pod:

```bash
kubectl get pods -n pqr-dev -w
```

**Cambio manual → reversión (`selfHeal`).** Escalar a mano, contradiciendo Git:

```bash
kubectl scale deployment pqr-service -n pqr-dev --replicas=4
```

Argo CD detecta la diferencia y vuelve a lo que dice Git:

```bash
kubectl get pods -n pqr-dev -w
```

Restaurar `replicaCount: 1` en Git con un nuevo commit. La pestaña **History and rollback** de la Application
muestra cada sincronización con el commit que la causó.

## 9. Apagar al terminar

Detener la máquina virtual y liberar memoria (el clúster y su contenido se conservan):

```bash
colima stop
```
