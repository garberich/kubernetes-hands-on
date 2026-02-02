# Kubernetes Fundamentals – Study Notes

Este repositorio contiene apuntes técnicos y comandos esenciales adquiridos durante un curso introductorio de Kubernetes.  
El objetivo es servir como material de referencia y repaso, enfocado en los conceptos fundamentales de la arquitectura de Kubernetes y su uso práctico en un entorno local con **Minikube**.

> Este repositorio no representa un proyecto productivo, sino un compendio técnico orientado al estudio, revisión y consolidación de conceptos clave de Kubernetes.

---

## 📌 Entorno de trabajo

- Kubernetes local utilizando Minikube  
- Docker como motor de contenedores  
- kubectl como herramienta de interacción con el cluster  

---

## 🚀 Instalación de Minikube

### Requisitos previos
- Docker instalado y funcionando correctamente

### Instalación
1. Descargar e instalar Minikube desde la documentación oficial.
2. Iniciar el cluster:
```
minikube start
```

### Uso de kubectl con Minikube

Si kubectl no está instalado localmente, se puede utilizar el binario incluido en Minikube:
```
minikube kubectl -- get po -A
```

### Configuración de alias (Linux)

Editar el archivo **~/.bashrc:**
```
nano ~/.bashrc
```

Agregar el alias:
```
alias kubectl="minikube kubectl --"
```

Aplicar los cambios:
```
source ~/.bashrc
```

Recursos disponibles en el cluster
```
kubectl api-resources
```
---
## 🧱 Pods

El Pod es la unidad más básica dentro de la arquitectura de Kubernetes.

- Un Pod puede contener uno o varios contenedores.
- Los contenedores dentro de un Pod comparten la red.
- No es posible que dos contenedores escuchen en el mismo puerto dentro del mismo Pod.
- Los conflictos de puertos deben resolverse a nivel de configuración.

## Comandos principales

### Crear un Pod manualmente:
```
kubectl run pod1 --image=nginx
```

### Ver logs de un Pod:
```
kubectl logs pod_name
```

### Describir un Pod:
```
kubectl describe pod pod_name
```

### Eliminar un Pod:
```
kubectl delete pod pod_name
```

### Acceder al Pod:
```
kubectl exec -it pod_name -- bash
```

### Ver logs de un contenedor específico:
```
kubectl logs pod_name -c container_name
```

### Acceder a un contenedor específico:
```
kubectl exec -it pod_name -c container_name -- bash
```

### Inspeccionar imágenes en ejecución:
```
kubectl describe po | grep image
```
---
## 📄 Manifiestos

Los manifiestos permiten definir de forma declarativa el estado deseado de los recursos en Kubernetes.

## Buenas prácticas

- Evitar que múltiples contenedores dentro de un Pod compartan el mismo puerto.
- Kubernetes no valida automáticamente conflictos de puertos.

## Comandos

### Aplicar un manifiesto:
```
kubectl apply -f manifest.yaml
```

### Eliminar recursos definidos en un manifiesto:
```
kubectl delete -f manifest.yaml
```

### Acceder a un contenedor creado por un manifiesto:
```
kubectl exec -it pod_name -c container_name -- bash
```
---

## 🏷️ Labels

Los Labels permiten identificar, agrupar y seleccionar recursos dentro del cluster.

## Comandos

### Listar Pods con sus labels:
```
kubectl get po --show-labels
```

### Filtrar Pods por label:
```
kubectl get po -l app=back
```
---

## 🔁 ReplicaSet

El ReplicaSet garantiza que siempre exista el número deseado de Pods en ejecución.

## Características

- Supervisa el estado de los Pods
- Crea nuevos Pods automáticamente ante fallos
- Utiliza labels y selectors para identificar los Pods que administra

Se recomienda definir una cantidad adecuada de réplicas según el entorno.

## Comandos

### Listar ReplicaSets:
```
kubectl get rs
```

### Listar ReplicaSets con labels:
```
kubectl get rs --show-labels
```
---

## 📦 Deployments

El Deployment amplía las capacidades del ReplicaSet.

## Funciones principales

- Mantiene el número deseado de Pods
- Gestiona actualizaciones de versiones
- Implementa rolling updates
- Permite rollback a versiones anteriores

## Cuando se actualiza una imagen:

- Se crea un nuevo ReplicaSet
- El ReplicaSet anterior no se elimina hasta que el nuevo sea estable

## Change Cause

Ejemplo de anotación en el manifiesto:

```
annotations:
  kubernetes.io/change-cause: "Imagen de Nginx 1.21"
```

## Comandos

### Ver historial de cambios:
```
kubectl rollout history deployment deployment-name
```

### Volver a una versión anterior:
```
kubectl rollout undo deployment deployment-name --to-revision=1
```
---

## Servicios

## Conceptos clave

### Endpoint

- Lista dinámica de IPs de los Pods asociados a un servicio
- Se actualiza automáticamente cuando los Pods cambian

### 🌐 Service

- Punto de acceso estable
- Balancea carga entre Pods disponibles
- Utiliza labels para identificar Pods objetivo


## Tipos de Servicios

## ClusterIP

- Accesible únicamente desde dentro del cluster
- Balancea carga usando el Endpoint
- Para acceso externo requiere NodePort o Ingress

Pod temporal para pruebas:
```
kubectl run curl-test --image=curlimages/curl --rm -it -- sh
```

Prueba de balanceo:
```
curl service-name:8080
```

## NodePort

- Expone el servicio mediante un puerto del nodo
- El puerto puede ser definido manualmente o asignado automáticamente

### Comandos:
```
kubectl get svc
minikube ip
curl MINIKUBE_IP:NODEPORT
```

## Ingress Controller

- Permite exponer múltiples servicios usando un único punto de entrada
- Enruta tráfico según el DNS solicitado
- Utiliza reglas definidas en manifiestos Ingress

### Habilitar Ingress en Minikube:
```
minikube addons enable ingress
```

### Obtener IP del Ingress:
```
kubectl get ingress
```

### Configuración de DNS local:
Editar el archivo **/etc/hosts** para mapear el DNS a la IP del Ingress.

Esto es necesario porque:

- El frontend puede exponerse por NodePort
- El backend (ClusterIP) solo es accesible internamente
- Ingress permite el enrutamiento correcto entre servicios

---

## 🗂️ Namespaces y Contextos

Los Namespaces permiten dividir un cluster en entornos lógicos independientes.

## Características

- Separación de recursos (desarrollo, pruebas, producción)
- Kubernetes incluye el namespace default
- Al eliminar un namespace se eliminan todos sus recursos

El Contexto define el namespace sobre el cual opera kubectl por defecto.

## Comandos

### Crear un namespace:
```
kubectl create ns namespace-name
```

### Ver Pods de un namespace:
```
kubectl get po -n namespace-name
```

### Crear un Pod en un namespace específico:
```
kubectl run pod1 --image=nginx -n namespace-name
```

### Eliminar un namespace:
```
kubectl delete ns namespace-name
```

### Cambiar el contexto actual:
```
kubectl config set-context --current --namespace=namespace-name
```

### Ver todos los Pods del cluster:
```
kubectl get po --all-namespaces
kubectl get po -A
```

---

## 📚 Notas finales

Estos apuntes están diseñados como material de referencia técnica para reforzar conceptos fundamentales de Kubernetes, su arquitectura y operación básica en entornos locales.
El enfoque está en comprender el funcionamiento interno de los recursos y su relación dentro del cluster, más que en configuraciones productivas avanzadas.