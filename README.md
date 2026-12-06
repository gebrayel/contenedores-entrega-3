# FinTech Solutions · Despliegue en Kubernetes (Actividad 3 · Contenedores)

Despliegue de la aplicación de gestión financiera (frontend + backend + MongoDB) en un
clúster de Amazon EKS con dos nodos worker, usando AWS Academy Learner Lab.

Cada uno trabaja en **su propia cuenta** del Learner Lab: en tu turno levantas el clúster con
estos pasos, despliegas lo que ya hay en `k8s/`, añades tu parte y al final lo borras todo.

> **El repositorio es público:** no subir credenciales de AWS ni `kubeconfig`. En los Secrets,
> solo contraseñas de prueba.

---

## 1. Nombres comunes (usarlos tal cual)

| Elemento | Nombre |
|---|---|
| Región | `us-east-1` |
| Clúster EKS | `fintech-cluster` |
| Grupo de nodos | `fintech-nodes` (2 × `t3.medium`) |
| Namespace | `fintech` |
| Service del frontend | `frontend` (puerto `80`) |
| Service del backend | `backend` (puerto `5000`) |
| Imagen del frontend | `andresmunoz0711/fintech-frontend:1.0` |
| Imagen del backend | `andresmunoz0711/fintech-backend:1.0` |
| Service de MongoDB (headless) | `mongodb` (puerto `27017`) |
| StorageClass | `ebs-gp3` (discos EBS gp3; PVC de MongoDB: `data-mongodb-0`, 5Gi) |
| ConfigMap | `backend-config` |
| Secret | `backend-secret` |
| Imagen de MongoDB | `mongo:7` |

**Etiquetas** en todos los objetos y Pods:

```yaml
labels:
  app: frontend                       # frontend | backend | mongodb
  tier: frontend                      # frontend | backend | database
  app.kubernetes.io/part-of: fintech
```

Los selectores de Services, NetworkPolicies y HPA usan `app: <componente>`.

**Manifiestos en `k8s/`**, numerados por orden de despliegue:

| Prefijo | Contenido | Turno |
|---|---|---|
| `00-` | Namespace | José |
| `10-` | ConfigMap y Secret | Andrés |
| `20-` | Almacenamiento y StatefulSet de MongoDB | Luis |
| `30-` | Deployments del frontend y del backend | Andrés |
| `40-` | Services y NetworkPolicies | Gebrayel |
| `50-` | RBAC (ServiceAccounts, Roles, RoleBindings) | Tobías |
| `60-` | HPA y monitorización | Tobías |

---

## 2. Requisitos

- Acceso a tu **AWS Academy Learner Lab**.
- Instalados en tu computador: **AWS CLI v2**, **kubectl** y **git**.

Comprobar:

```bash
aws --version
kubectl version --client
git --version
```

---

## 3. Credenciales del Learner Lab (en cada sesión)

El Learner Lab no usa `aws login`: da credenciales temporales que hay que copiar.
**Caducan al terminar la sesión** (4 h), así que este paso se repite cada vez.

1. En el curso: **Modules → Launch AWS Academy Learner Lab → Start Lab**. Esperar a que el
   círculo junto a **AWS** esté en **verde**.
2. En la terminal **de tu computador** (no la del lab):

   ```bash
   mkdir -p ~/.aws
   cat > ~/.aws/credentials
   ```

   La terminal queda esperando.
3. En el lab: **AWS Details → AWS CLI: Show**, copiar el bloque completo, pegarlo en la terminal,
   pulsar **Enter** y luego **Ctrl+D**.
4. Renombrar el perfil a `learnerlab` y cargar las variables:

   ```bash
   sed -i '' 's/\[default\]/[learnerlab]/' ~/.aws/credentials   # en Linux: sed -i 's/...'
   export AWS_PROFILE=learnerlab
   export AWS_DEFAULT_REGION=us-east-1
   export AWS_PAGER=""
   ```

5. Comprobar la conexión:

   ```bash
   aws sts get-caller-identity
   ```

   Debe aparecer un `Arn` que contiene `voclabs`.

> Ojo: `cat > ~/.aws/credentials` **reemplaza** el archivo. Si ya tienes otros perfiles ahí,
> guárdalos antes.
>
> Los `export` solo valen para esa ventana de terminal: si abres otra, repítelos.

---

## 4. Levantar el clúster (≈ 15-20 min)

Los IDs de cuenta, VPC y subredes **son distintos en cada cuenta**: por eso se obtienen con
comandos en lugar de copiarlos.

### 4.1 Rol IAM

El Learner Lab no permite crear roles IAM. Se usa el rol ya existente `LabRole`, tanto para el
control plane como para los nodos.

```bash
export ROLE_ARN=$(aws iam get-role --role-name LabRole --query Role.Arn --output text)
echo $ROLE_ARN
```

### 4.2 Red: VPC por defecto y subredes

Se usan las subredes de las zonas `us-east-1a`, `us-east-1b` y `us-east-1c`
(`us-east-1e` no admite EKS).

```bash
export VPC_ID=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' --output text)

export SUBNETS=$(aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=$VPC_ID Name=availability-zone,Values=us-east-1a,us-east-1b,us-east-1c \
  --query 'Subnets[].SubnetId' --output text | tr '\t' ',')

echo $VPC_ID
echo $SUBNETS
```

`SUBNETS` debe mostrar 3 IDs separados por comas.

### 4.3 Control plane (≈ 10 min)

```bash
aws eks create-cluster \
  --name fintech-cluster \
  --role-arn $ROLE_ARN \
  --resources-vpc-config subnetIds=$SUBNETS

aws eks wait cluster-active --name fintech-cluster
aws eks describe-cluster --name fintech-cluster --query cluster.status --output text
```

`wait` se queda esperando hasta que el clúster esté listo. El último comando debe mostrar
`ACTIVE`.

### 4.4 Nodos worker (≈ 5 min)

```bash
aws eks create-nodegroup \
  --cluster-name fintech-cluster \
  --nodegroup-name fintech-nodes \
  --node-role $ROLE_ARN \
  --subnets $(echo $SUBNETS | tr ',' ' ') \
  --instance-types t3.medium \
  --disk-size 20 \
  --scaling-config minSize=2,maxSize=2,desiredSize=2

aws eks wait nodegroup-active --cluster-name fintech-cluster --nodegroup-name fintech-nodes
```

Aquí las subredes van **separadas por espacios**: `$(echo $SUBNETS | tr ',' ' ')` cambia las
comas por espacios.

### 4.5 Conectar kubectl

```bash
aws eks update-kubeconfig --name fintech-cluster --region us-east-1
kubectl get nodes -o wide
```

Deben aparecer **2 nodos en `Ready`**. (El control plane no aparece: en EKS lo administra AWS.)

Si `kubectl` intenta conectarse a `localhost:8080`, el `update-kubeconfig` no se ejecutó bien:
revisa que los `export` del paso 3 estén cargados y repítelo.

### 4.6 Add-on EBS (disco de MongoDB)

Primero subir el `hop limit` de los nodos a 2, si no el driver no arranca en el Learner Lab:

```bash
for id in $(aws ec2 describe-instances --filters Name=tag:eks:nodegroup-name,Values=fintech-nodes Name=instance-state-name,Values=running --query 'Reservations[].Instances[].InstanceId' --output text); do
  aws ec2 modify-instance-metadata-options --instance-id $id --http-put-response-hop-limit 2 --http-tokens required
done
```

Después instalar el add-on:

```bash
aws eks create-addon --cluster-name fintech-cluster --addon-name aws-ebs-csi-driver --resolve-conflicts OVERWRITE
aws eks wait addon-active --cluster-name fintech-cluster --addon-name aws-ebs-csi-driver
```

### 4.7 Namespace del proyecto

```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl get namespace fintech --show-labels
```

### 4.8 metrics-server (para el HPA)

El HPA y `kubectl top` leen el consumo de CPU de este add-on.

```bash
aws eks create-addon --cluster-name fintech-cluster --addon-name metrics-server
aws eks wait addon-active --cluster-name fintech-cluster --addon-name metrics-server
kubectl top nodes
```

`kubectl top nodes` puede tardar un minuto en devolver datos la primera vez.

---

## 5. Desplegar lo que ya hay

```bash
git pull
kubectl apply -f k8s/
kubectl get all -n fintech
kubectl get hpa -n fintech
```

Los dos HPA deben mostrar un porcentaje de CPU (no `<unknown>`) cuando metrics-server ya
está activo.

### 5.1 Monitorización: Prometheus y Grafana

Se instala el chart `kube-prometheus-stack` con Helm, recortado para que entre en dos
`t3.medium` (sin Alertmanager, sin disco, retención de 6 h). Los valores están en
`monitoring/kube-prometheus-stack-values.yaml`.

**Helm** (si no lo tienes; en CloudShell se instala en tu carpeta personal, que se conserva):

```bash
mkdir -p ~/bin
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 \
  | HELM_INSTALL_DIR=$HOME/bin USE_SUDO=false bash
export PATH=$HOME/bin:$PATH
helm version
```

**Contraseña de Grafana:** se genera al instalar y se guarda **fuera del repo**. No se sube
ni se escribe en ningún archivo de `k8s/` o `monitoring/`.

```bash
[ -f ~/grafana-pass.txt ] || openssl rand -base64 18 > ~/grafana-pass.txt
chmod 600 ~/grafana-pass.txt
```

**Instalación** (≈ 3-5 min):

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  --version 94.5.0 \
  -n monitoring --create-namespace \
  -f monitoring/kube-prometheus-stack-values.yaml \
  --set grafana.adminPassword="$(cat ~/grafana-pass.txt)" \
  --wait --timeout 10m

helm list -n monitoring
kubectl get pods -n monitoring
```

Todos los Pods deben quedar en `Running`. Para cambiar valores después, el mismo comando
con `helm upgrade` en lugar de `helm install`.

**Acceso a Grafana:** el Service es `ClusterIP` (no se publica a Internet). Se entra con un
túnel desde **tu computador**, no desde CloudShell (CloudShell no puede abrir un puerto
hacia tu navegador). Con las credenciales del paso 3 y el `update-kubeconfig` del paso 4.5
hechos en tu computador:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

Abrir <http://localhost:3000>, usuario `admin` y la contraseña de `~/grafana-pass.txt`.
Dashboards útiles: **Kubernetes / Compute Resources / Namespace (Pods)** con el namespace
`fintech`, y en **Explore** la consulta
`kube_horizontalpodautoscaler_status_current_replicas{namespace="fintech"}`.

---

## 6. Borrar todo al terminar el turno

El control plane, los nodos, los balanceadores y los discos **cobran crédito aunque el lab
esté cerrado**. Borrar en este orden:

```bash
# 0. La monitorización (si la instalaste)
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring

# 1. La app: al borrar el namespace, Kubernetes elimina los balanceadores y discos que creó
kubectl delete namespace fintech

# 2. Esperar a que se borre el disco de MongoDB (debe salir vacío)
kubectl get pv

# 3. Los nodos
aws eks delete-nodegroup --cluster-name fintech-cluster --nodegroup-name fintech-nodes
aws eks wait nodegroup-deleted --cluster-name fintech-cluster --nodegroup-name fintech-nodes

# 4. El clúster
aws eks delete-cluster --name fintech-cluster
aws eks wait cluster-deleted --name fintech-cluster
```

Comprobar que no queda nada cobrando (todo debe salir vacío):

```bash
aws eks list-clusters
aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerName' --output text
aws elb describe-load-balancers --query 'LoadBalancerDescriptions[].LoadBalancerName' --output text
aws ec2 describe-volumes --filters Name=status,Values=available --query 'Volumes[].VolumeId' --output text
```

Si queda algún volumen suelto: `aws ec2 delete-volume --volume-id <id>`.

---

## 7. Notas

### Add-ons que hará falta añadir

El clúster se crea **sin add-ons extra**. Quien necesite uno lo añade a la sección 4 de este
README para que se instale cada día:

- **NetworkPolicies (Gebrayel):** activar la opción en el `vpc-cni`; sin ella las
  NetworkPolicies se aplican pero no tienen efecto.

  ```bash
  aws eks create-addon --cluster-name fintech-cluster --addon-name vpc-cni \
    --configuration-values '{"enableNetworkPolicy":"true"}' --resolve-conflicts OVERWRITE
  ```

- **Volúmenes persistentes:** add-on `aws-ebs-csi-driver`, ya incluido en el paso 4.6.
- **Métricas y HPA (Tobías):** add-on `metrics-server`, ya incluido en el paso 4.8.

### La app (Act. 2)

- Código, Dockerfiles y `compose.yaml` en `18-Job-Board/`.
- El frontend **no llama al backend con `localhost`**: la imagen se construye con
  `--build-arg API_URL=/api/jobs` (ruta relativa), así que el navegador pide `/api/...` al
  mismo nginx que sirve la web. nginx (ConfigMap `frontend-nginx-config`) reenvía `/api/` al
  Service `backend:5000` dentro del clúster.

