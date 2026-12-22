# Full-Stack App: Users & Bookings

A full-stack web application that manages users and bookings, containerized with Docker and deployed on Kubernetes (Minikube).

Authors: Yiska Gabay & Yiska Berkovich

Original template: provided by the course instructor (the link is in the submission sheet).

## Architecture

| Component | Technology | Internal port |
|-----------|-----------|---------------|
| `frontend` | React 18, Tailwind CSS, Vite, served by nginx | 80 |
| `backend` (User Service) | Java 17, Spring Boot 3.4 | 8080 |
| `backend-booking` (Booking Service) | Java 17, Spring Boot 3.4 | 8081 |
| `postgres` | PostgreSQL 16 (one schema per service) | 5432 |

The browser only talks to the frontend. nginx forwards `/api/v1/users` to the User Service and `/api/v1/bookings` to the Booking Service. Only the backends talk to the database.

## Project structure

```
.
├── frontend/           # React app + nginx.conf + Dockerfile
├── backend/            # User Service (Spring Boot) + Dockerfile
├── backend-booking/    # Booking Service (Spring Boot) + Dockerfile
├── database/           # SQL init scripts (schemas, tables, seed data)
├── k8s/                # Kubernetes manifests (Minikube)
├── docker-compose.yml  # Run everything with Docker Compose
└── .env.example        # Environment variable template
```

## Option 1: Run with Docker Compose

Requirements: Docker Desktop.

```bash
docker compose up --build
```

Open http://localhost:3000 (users page: http://localhost:3000/users).

- **Data persistence:** the database uses the named volume `postgres_data`, so data survives `docker compose down`. Do **not** use `docker compose down -v` unless you want to delete the data.
- **Network security:** two separate networks are used. `frontend-network` connects the frontend and the backends. `db-network` (internal) connects only the backends and PostgreSQL. The frontend cannot reach the database, and port 5432 is not published to the host.
- **Configuration:** copy `.env.example` to `.env` to override the defaults. The values in this repository are demo values only.

To stop:

```bash
docker compose down
```

## Option 2: Run on Kubernetes (Minikube)

Requirements: Docker, `kubectl`, `minikube`.

### 1. Start the cluster

```bash
minikube start --driver=docker --cpus=2 --memory=3072
kubectl get nodes
```

### 2. Create a namespace and use it

```bash
kubectl create namespace fullstack-app
kubectl config set-context --current --namespace=fullstack-app
```

### 3. Build the images inside Minikube

The image names must match the manifests in `k8s/`.

```bash
minikube image build -t fullstack-backend:v1 ./backend
minikube image build -t fullstack-booking:v1 ./backend-booking
minikube image build -t fullstack-frontend:v1 ./frontend
minikube image ls
```

The Deployments use `imagePullPolicy: IfNotPresent`, so the cluster uses these local images.

### 4. Deploy

```bash
kubectl apply -f k8s/
kubectl get deployments,pods,services,pvc
```

Wait until every pod is `1/1 Running` and the PVC is `Bound`.

### 5. Open the application

Directly through the frontend Service:

```bash
kubectl port-forward service/frontend 8080:80
```

Open http://localhost:8080.

### 6. Production features (Stage C)

- **ConfigMap and Secret:** non-sensitive settings are in ConfigMap `app-config`, credentials are in Secret `app-secret` (`k8s/00-config-secret.yaml`). The pods read them with `envFrom` and `secretKeyRef`.
- **Probes:** every component has a readiness probe, and the backends and Postgres also have a liveness probe. The backends are checked on `/api/v1/users` and `/api/v1/bookings`.
- **Resources and scaling:** every container has requests and limits, and the User Service backend runs with 2 replicas. The database is not scaled (see below).
- **Ingress:** a single entry point routes `/api/v1/users` to `backend`, `/api/v1/bookings` to `backend-booking` and `/` to `frontend`.

Enable the Ingress controller and the metrics server once:

```bash
minikube addons enable ingress
minikube addons enable metrics-server
kubectl get ingress
```

With the Docker driver on Windows, open a local tunnel to the controller and browse http://localhost:8080 :

```bash
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80
```

Logs and metrics:

```bash
kubectl logs -f -l app=backend --prefix
kubectl top nodes
kubectl top pods
```

### Secrets

The password in `k8s/00-config-secret.yaml` is a **demo value** (`demo-password-change-me`). Never commit a real password. For a real environment, create the Secret locally instead:

```bash
kubectl create secret generic app-secret -n fullstack-app \
  --from-literal=DB_USERNAME=<user> --from-literal=DB_PASSWORD=<real-password>
```

`k8s/secret.yaml` and `k8s/*.local.yaml` are listed in `.gitignore`.

### Manifests

| File | Resource |
|------|----------|
| `00-config-secret.yaml` | ConfigMap `app-config` and Secret `app-secret` (demo credentials) |
| `01-db-init-configmap.yaml` | ConfigMap `db-init` with the SQL init scripts |
| `02-postgres-pvc.yaml` | PersistentVolumeClaim `postgres-pvc` (1Gi) |
| `03-postgres.yaml` | Postgres Deployment (1 replica, `Recreate`) and ClusterIP Service |
| `04-backend.yaml` | User Service Deployment (2 replicas, probes, resources) and ClusterIP Service |
| `05-backend-booking.yaml` | Booking Service Deployment and ClusterIP Service |
| `06-frontend.yaml` | Frontend Deployment and ClusterIP Service |
| `ingress.yaml` | Ingress `app-ingress` (nginx) |

### Persistence test

1. Add a user in the app.
2. Delete the database pod: `kubectl delete pod <postgres-pod-name>`
3. Wait for Kubernetes to create a new pod (`kubectl get pods`).
4. Refresh the app. The user is still there, because the data lives on the PVC and not in the pod.

### Why the database is not scaled like the backend

The backends are stateless, so extra replicas simply share the load. The database is stateful and its volume is `ReadWriteOnce`. Several Postgres pods writing to the same data directory would corrupt the data, and extra replicas do not copy the data between them. This is why the Postgres Deployment uses `replicas: 1` and the `Recreate` strategy.

## Development without Docker

```bash
# Frontend (http://localhost:5173)
cd frontend
npm install
npm run dev
```

The backends are Maven projects (`mvn spring-boot:run` inside `backend` and `backend-booking`) and need a running PostgreSQL with the scripts from `database/`.

## API documentation

When running with Compose, Swagger UI of the User Service is available at http://localhost:8080/swagger-ui.html.
