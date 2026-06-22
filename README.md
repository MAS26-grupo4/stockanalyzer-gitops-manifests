# StockAnalyzer — Manifiestos Kubernetes

Manifiestos K8s declarativos para desplegar la imagen de [stockanalyzer-gitops](https://github.com/MAS26-grupo4/stockanalyzer-gitops) sobre cualquier clúster Kubernetes.

## Estructura

```
.
├── namespace.yaml      # Namespace stockanalyzer
├── deployment.yaml     # Deployment con 2 réplicas
├── service.yaml        # Service ClusterIP exponiendo el puerto 80 → 8000
└── hpa.yaml            # HorizontalPodAutoscaler (CPU 70%, 2-5 réplicas)
```

Sin Helm, sin Kustomize, sin overlays. 4 archivos planos, fáciles de leer y de aplicar con `kubectl apply -f`.

## Imagen desplegada

`ghcr.io/mas26-grupo4/stockanalyzer-gitops:v1.1.0` — debe estar **pública** en ghcr.io para que el clúster haga pull sin credenciales.

Verificar visibilidad: https://github.com/orgs/MAS26-grupo4/packages/container/stockanalyzer-gitops/settings

## Aplicar

```bash
kubectl apply -f namespace.yaml,deployment.yaml,service.yaml,hpa.yaml
kubectl -n stockanalyzer get all
```

## Validar

```bash
# Pods
kubectl -n stockanalyzer get pods -l app=stockanalyzer

# Logs
kubectl -n stockanalyzer logs -l app=stockanalyzer --tail=50

# Probar el servicio (port-forward)
kubectl -n stockanalyzer port-forward svc/stockanalyzer 8000:80
curl http://127.0.0.1:8000/docs
curl http://127.0.0.1:8000/api/v1/ticker/AAPL

# Estado del HPA
kubectl -n stockanalyzer get hpa
```

## Actualizar la imagen

Editar `deployment.yaml`, cambiar el tag de `image:` y commitear:

```bash
# Ejemplo: bump a v1.3.0
# image: ghcr.io/mas26-grupo4/stockanalyzer-gitops:v1.3.0
git add deployment.yaml
git commit -m "bump: image v1.1.0 → v1.3.0"
git push origin main
```

Si usás Argo CD o Flux contra este repo, el cambio se sincroniza solo.
