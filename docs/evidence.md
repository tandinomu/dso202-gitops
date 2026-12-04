<!--
=============================================================================
File        : docs/evidence.md
Assignment  : DSO202 Assignment 4
Descriptor  : Unit IV 4.1 to 4.4 - evidence for every task
Purpose     : The report for the assignment: one section per task, each with
              the commands that were run, their real output, screenshots, and
              an observation. No credential value or sealing key appears here.
=============================================================================
-->

# DSO202 Assignment 4: GitOps Delivery of the Task Tracker with Argo CD

## Introduction

Assignments 1 to 3 built the three tier Task Tracker (frontend, backend and PostgreSQL), added a quota, limits and RBAC to its namespace, and packaged it as a Helm chart. In each of them a person ran a command to put the application on the cluster. This assignment removes that step. Argo CD runs inside the cluster, reads the desired state from the public repository `https://github.com/tandinomu/dso202-gitops.git`, and keeps the cluster equal to it.

The application is delivered to two environments. Dev (`dso202-dev`) follows the branch `main` and syncs automatically, with prune and self heal, so every merge is deployed within about a minute. Staging (`dso202-staging`) is pinned to a Git tag and syncs only when a person triggers it, so promotion to staging is a reviewed change to the tag followed by a manual sync.

All versions are pinned: Argo CD and the `argocd` command line tool v3.5.6, the Sealed Secrets chart 2.20.0 with controller and `kubeseal` 0.40.0, and the tutor issued images `sarojsanyasi/dso202-frontend`, `sarojsanyasi/dso202-backend` and `sarojsanyasi/dso202-db` at tag `1.0`. Database credentials are kept in Git only as SealedSecrets.

The four GitOps principles (declarative, versioned and immutable, pulled automatically, continuously reconciled) are each shown with evidence from the running system in the task sections, and summarised in the table near the end of this report.

## Environment

| Item | Value |
|---|---|
| Docker | 29.7.2 |
| kind | v0.33.0, node image `kindest/node:v1.37.0` |
| kubectl | v1.37.1 (Kustomize v5.8.1) |
| Helm | v4.3.0 |
| Git | 2.54.0 |
| Argo CD and `argocd` | v3.5.6 |
| Sealed Secrets chart / controller / `kubeseal` | 2.20.0 / 0.40.0 / 0.40.0 |
| Cluster | `dso202-gitops` (context `kind-dso202-gitops`), one control plane and two workers |
| Repository | `https://github.com/tandinomu/dso202-gitops.git` |
| Commit SHA of `main` at submission | recorded at submission |
| Tags | recorded at submission |

## Task 1: Repository, Chart Contract and Cluster

### Goal

The repository is assembled from the earlier assignments and the Helm chart is adjusted so that Argo CD can deliver it. The task proves that the chart meets the chart contract C1 to C11, that the tools are at the pinned versions, and that a new cluster exists with host port 30080 mapped.

### What was done

The repository was created on GitHub and `.gitignore` ([.gitignore](../.gitignore), Listing 1) was committed first, before any other file. The history was then built one logical change per commit:

```bash
git log --oneline --reverse
```

```text
1c091fa Add .gitignore to keep sealing keys and plaintext Secrets out of Git
ca4d10b Add kind cluster configuration from Practical 1
9508f76 Add Task Tracker chart from Assignment 3, adjusted to the chart contract
890b671 Add dev and staging values files with baseline image tags 1.0
bb177aa Add Assignment 2 quota and limits for dev and staging
44e4d9c Add Assignment 2 read-only RBAC for dev and staging
65e5ace Add README with purpose, environments and pinned versions
```

The files added in this task are:

| File | Source and change |
|---|---|
| [cluster/kind-cluster.yaml](../cluster/kind-cluster.yaml) | The Practical 1 configuration. The cluster name is `dso202-gitops`. The pinned node image lines were removed, as the Practical 1 comment instructs for kind releases newer than v0.32.0. Host port 30080 stays mapped. |
| [charts/tasktracker/](../charts/tasktracker/) | The Assignment 3 chart, adjusted to the contract below. The images, ports, variable names and database name are the ones used in Assignment 1. |
| [environments/dev/values.yaml](../environments/dev/values.yaml) | Image tags `1.0`, one replica per tier, NodePort 30080, `existingSecret`. |
| [environments/staging/values.yaml](../environments/staging/values.yaml) | The same keys with NodePort 30081. |
| [platform/dev/quota-and-limits.yaml](../platform/dev/quota-and-limits.yaml), [platform/staging/quota-and-limits.yaml](../platform/staging/quota-and-limits.yaml) | The Assignment 2 ResourceQuota and LimitRange with the original values, namespace changed. |
| [platform/dev/rbac.yaml](../platform/dev/rbac.yaml), [platform/staging/rbac.yaml](../platform/staging/rbac.yaml) | The Assignment 2 ServiceAccount, Role and RoleBinding, namespace changed. |

The chart contract and where each requirement is satisfied:

| # | Requirement | Where it is satisfied (file and key) |
|---|---|---|
| C1 | Image repository and tag are values | `values.yaml`: `database.image.repository`, `backend.image.repository`, `frontend.image.repository`; `environments/<env>/values.yaml`: `<tier>.image.tag`. Templates build the image from these values and use `required`, so no tag is written in a template. |
| C2 | Per tier configuration from values | `values.yaml`: `database.env`, `backend.env` (`DB_HOST`, `DB_PORT`, `DB_NAME`, `APP_PORT`, `CORS_ORIGIN`), `frontend.env` (`BACKEND_URL`). Each map is rendered into a ConfigMap and loaded with `envFrom`, so a new variable is a values change only. |
| C3 | No Secret rendered, credentials from `existingSecret` | `values.yaml` and both environment files: `existingSecret: tasktracker-credentials`. `secretKeyRef` in `templates/database.yaml` and `templates/backend.yaml`. |
| C4 | Readiness probes on all three tiers | `templates/database.yaml` (`pg_isready`), `templates/backend.yaml` (`GET /api/status` from `backend.readinessPath`), `templates/frontend.yaml` (`GET /`). |
| C5 | Sync waves 0, 1, 2 | `argocd.argoproj.io/sync-wave`: `"0"` on the StatefulSet in `templates/database.yaml`, `"1"` on the Deployment in `templates/backend.yaml`, `"2"` on the Deployment in `templates/frontend.yaml`. |
| C6 | `progressDeadlineSeconds: 120` | `values.yaml`: `rollout.progressDeadlineSeconds`, used by both Deployments. |
| C7 | Requests and limits on every container | `values.yaml`: `database.resources`, `backend.resources`, `frontend.resources`. |
| C8 | No Namespace, ResourceQuota, LimitRange, Role or RoleBinding | The chart renders only the kinds listed below. These objects live in `platform/<env>/`. |
| C9 | Ingress disabled by default | The chart has no Ingress template. |
| C10 | Frontend NodePort, port number as a value | `values.yaml`: `frontend.service.type: NodePort`; `environments/dev/values.yaml`: `frontend.service.nodePort: 30080`; `environments/staging/values.yaml`: `frontend.service.nodePort: 30081`. |
| C11 | `helm lint` clean, `helm template` works for both environments | Output below. |

### Commands and output

#### Tool check (section 3.2)

```bash
docker version --format '{{.Server.Version}}'
kind version
kubectl version --client
helm version --short
git --version
argocd version --client
kubeseal --version
```

```text
29.7.2
kind v0.33.0 go1.27.0 darwin/arm64
Client Version: v1.37.1
Kustomize Version: v5.8.1
v4.3.0+gbec5b06
git version 2.54.0 (Apple Git-157)
argocd: v3.5.6+c2b1e30
  BuildDate: 2026-10-20T19:01:52Z
  GitCommit: c2b1e3017e2cec86b122172e861dcd026453ae44
  GitTreeState: clean
  GoVersion: go1.26.10
  Compiler: gc
  Platform: darwin/arm64
kubeseal version: 0.40.0
```

![Tool check](screenshots/task01-01-tool-check.png)

*Every tool runs. Argo CD's command line tool is v3.5.6 and `kubeseal` is 0.40.0, matching the pinned versions; both were installed from their release pages and checked against the published SHA-256 checksums.*

#### Sealed Secrets chart version

The repository was first added earlier in this task. The commands were run again for the screenshot, so `helm repo add` reports that it already exists.

```bash
helm repo add sealed-secrets https://bitnami.github.io/sealed-secrets
helm repo update
helm search repo sealed-secrets/sealed-secrets --versions | head -5
```

```text
"sealed-secrets" already exists with the same configuration, skipping
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "kong" chart repository
...Successfully got an update from the "sealed-secrets" chart repository
...Successfully got an update from the "hashicorp" chart repository
...Successfully got an update from the "argo" chart repository
Update Complete. ⎈Happy Helming!⎈
NAME                         	CHART VERSION	APP VERSION	DESCRIPTION
sealed-secrets/sealed-secrets	2.22.0       	0.41.2     	Helm chart for the sealed-secrets controller.
sealed-secrets/sealed-secrets	2.21.0       	0.41.2     	Helm chart for the sealed-secrets controller.
sealed-secrets/sealed-secrets	2.20.0       	0.40.0     	Helm chart for the sealed-secrets controller.
sealed-secrets/sealed-secrets	2.19.3       	0.39.1     	Helm chart for the sealed-secrets controller.
```

![Sealed Secrets chart 2.20.0 listed](screenshots/task01-02-sealed-secrets-chart-2-20-0.png)

*The Helm repository lists the pinned chart 2.20.0 with controller version 0.40.0.*

#### helm lint for both environments

```bash
helm lint charts/tasktracker -f environments/dev/values.yaml
helm lint charts/tasktracker -f environments/staging/values.yaml
```

```text
==> Linting charts/tasktracker
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
==> Linting charts/tasktracker
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

![helm lint for dev and staging](screenshots/task01-03-helm-lint-dev-staging.png)

*Both values files lint with no errors; the only message is the informational icon note.*

#### Kinds rendered by the chart

```bash
helm template tasktracker charts/tasktracker -f environments/dev/values.yaml | grep '^kind:' | sort | uniq -c
helm template tasktracker charts/tasktracker -f environments/staging/values.yaml | grep -c '^kind:'
```

```text
   3 kind: ConfigMap
   2 kind: Deployment
   3 kind: Service
   1 kind: ServiceAccount
   1 kind: StatefulSet
10
```

![Kinds rendered by the chart](screenshots/task01-04-chart-rendered-kinds.png)

*Dev renders ten objects of five namespaced kinds, with no Secret, Namespace, ResourceQuota, LimitRange, Role or RoleBinding; staging renders the same ten objects.*

#### Cluster

The clusters from the earlier assignments were still present and one of them held host port 30080. Their containers were stopped with `docker stop` instead of deleting the clusters, which frees the port while keeping the earlier work.

```bash
kind get clusters
docker ps -a --filter name=dso202 --format '{{.Names}}   {{.Status}}'
```

```text
dso202
dso202-p2
dso202-control-plane   Exited (137) 27 minutes ago
dso202-worker2   Exited (130) 27 minutes ago
dso202-worker   Exited (130) 27 minutes ago
dso202-p2-control-plane   Exited (137) 27 minutes ago
```

![Earlier clusters stopped](screenshots/task01-05-old-clusters-stopped.png)

*The earlier clusters exist but their containers are stopped, so port 30080 is free.*

```bash
kind create cluster --name dso202-gitops --config cluster/kind-cluster.yaml
```

```text
Creating cluster "dso202-gitops" ...
 ✓ Ensuring node image (kindest/node:v1.37.0) 🖼️
 ✓ Preparing nodes 📦 📦 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
 ✓ Joining worker nodes 🚜
Set kubectl context to "kind-dso202-gitops"
You can now use your cluster with:

kubectl cluster-info --context kind-dso202-gitops

Not sure what to do next? 😅  Check out https://kind.sigs.k8s.io/docs/user/quick-start/
```

![kind create cluster](screenshots/task01-06-kind-create-cluster.png)

*The cluster `dso202-gitops` is created from the repository's kind configuration.*

```bash
kubectl config current-context
kubectl get nodes
docker ps --filter name=dso202-gitops --format '{{.Names}}   {{.Ports}}'
```

```text
kind-dso202-gitops
NAME            STATUS   ROLES           AGE     VERSION
control-plane   Ready    control-plane   5m37s   v1.37.0
worker-node-1   Ready    <none>          5m23s   v1.37.0
worker-node-2   Ready    <none>          5m23s   v1.37.0
dso202-gitops-control-plane   127.0.0.1:30080->30080/tcp, 127.0.0.1:57999->6443/tcp
dso202-gitops-worker
dso202-gitops-worker2
```

![Nodes and port mapping](screenshots/task01-07-nodes-and-port-30080.png)

*The context is `kind-dso202-gitops`, all three nodes are Ready, and host port 30080 is mapped on the control plane node.*

### Observation

The chart passes `helm lint` for both environments and renders exactly five kinds: ConfigMap, Deployment, Service, ServiceAccount and StatefulSet. The `Job` kind joins this list in Task 5, when the smoke test hook is added, and the project whitelist in Task 3 is built from this list. Because the chart renders no Secret and no platform kinds, the workload project can later be restricted to namespaced workload kinds only. The new cluster maps host port 30080, which the dev frontend NodePort uses in Task 5.

## Task 2: Install Argo CD Declaratively

### Goal

Argo CD is installed from pinned, declarative files in the repository rather than from a command typed by hand. The task proves that the installation itself is versioned: the exact release and every local setting are files in Git.

### What was done

Four files were added under `bootstrap/argocd/`, exactly as Listings 2 to 5:

| File | Purpose |
|---|---|
| [bootstrap/argocd/namespace.yaml](../bootstrap/argocd/namespace.yaml) | The `argocd` namespace, which the upstream manifest does not create. |
| [bootstrap/argocd/kustomization.yaml](../bootstrap/argocd/kustomization.yaml) | Pulls the upstream `install.yaml` pinned to tag `v3.5.6`, places every namespaced object in `argocd`, and applies the two patches. |
| [bootstrap/argocd/argocd-cm-patch.yaml](../bootstrap/argocd/argocd-cm-patch.yaml) | Polling every 60 seconds with 10 seconds of jitter, the `reviewer` account, and the health check for Application resources. |
| [bootstrap/argocd/argocd-rbac-cm-patch.yaml](../bootstrap/argocd/argocd-rbac-cm-patch.yaml) | An empty default role and read access for `reviewer` to the `dso202` project only. |

The result was rendered and checked before anything was applied, then applied with server side apply.

### Commands and output

#### Render checks (step 2)

```bash
kubectl kustomize bootstrap/argocd | grep -E '^kind: (Deployment|StatefulSet)$' | sort | uniq -c
kubectl kustomize bootstrap/argocd | grep 'image:' | sort -u
```

```text
   6 kind: Deployment
   1 kind: StatefulSet
        image: ghcr.io/dexidp/dex:v2.45.1
        image: public.ecr.aws/docker/library/redis:8.2.3-alpine
        image: quay.io/argoproj/argocd:v3.5.6
```

![Render checks](screenshots/task02-01-kustomize-render-checks.png)

*The render contains 6 Deployments and 1 StatefulSet, and its images come from ghcr.io, public.ecr.aws and quay.io, with Argo CD at v3.5.6.*

```bash
kubectl kustomize bootstrap/argocd | grep -E '^  namespace:' | sort | uniq -c
```

```text
  59   namespace: argocd
```

![Every namespaced object in argocd](screenshots/task02-02-objects-in-argocd-namespace.png)

*All 59 namespaced objects in the render are placed in the `argocd` namespace.*

#### Server side apply (step 3)

The output of the apply is 60 lines long, so it was saved to `argocd-apply.log` (ignored by Git through the `*.log` rule) and is shown in two parts.

```bash
kubectl apply -k bootstrap/argocd --server-side --force-conflicts > argocd-apply.log 2>&1; echo "exit code: $?"
wc -l < argocd-apply.log
git check-ignore -v argocd-apply.log
```

```text
exit code: 0
      60
.gitignore:18:*.log	argocd-apply.log
```

![Server side apply](screenshots/task02-03-apply-server-side.png)

*The server side apply finished with exit code 0 and produced 60 lines of output.*

```bash
sed -n '1,30p' argocd-apply.log
```

```text
namespace/argocd serverside-applied
customresourcedefinition.apiextensions.k8s.io/applications.argoproj.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/applicationsets.argoproj.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/appprojects.argoproj.io serverside-applied
serviceaccount/argocd-application-controller serverside-applied
serviceaccount/argocd-applicationset-controller serverside-applied
serviceaccount/argocd-dex-server serverside-applied
serviceaccount/argocd-notifications-controller serverside-applied
serviceaccount/argocd-redis serverside-applied
serviceaccount/argocd-repo-server serverside-applied
serviceaccount/argocd-server serverside-applied
role.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-dex-server serverside-applied
role.rbac.authorization.k8s.io/argocd-notifications-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-redis serverside-applied
role.rbac.authorization.k8s.io/argocd-server serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-server serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-dex-server serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-notifications-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-redis serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-server serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-server serverside-applied
configmap/argocd-cm serverside-applied
```

![Apply output part 1](screenshots/task02-04-apply-output-1.png)

*Part 1: the namespace, the three CRDs, the ServiceAccounts, Roles, ClusterRoles and their bindings, and `argocd-cm`.*

```bash
sed -n '31,60p' argocd-apply.log
```

```text
configmap/argocd-cmd-params-cm serverside-applied
configmap/argocd-gpg-keys-cm serverside-applied
configmap/argocd-notifications-cm serverside-applied
configmap/argocd-rbac-cm serverside-applied
configmap/argocd-ssh-known-hosts-cm serverside-applied
configmap/argocd-tls-certs-cm serverside-applied
secret/argocd-notifications-secret serverside-applied
secret/argocd-secret serverside-applied
service/argocd-applicationset-controller serverside-applied
service/argocd-dex-server serverside-applied
service/argocd-metrics serverside-applied
service/argocd-notifications-controller-metrics serverside-applied
service/argocd-redis serverside-applied
service/argocd-repo-server serverside-applied
service/argocd-server serverside-applied
service/argocd-server-metrics serverside-applied
deployment.apps/argocd-applicationset-controller serverside-applied
deployment.apps/argocd-dex-server serverside-applied
deployment.apps/argocd-notifications-controller serverside-applied
deployment.apps/argocd-redis serverside-applied
deployment.apps/argocd-repo-server serverside-applied
deployment.apps/argocd-server serverside-applied
statefulset.apps/argocd-application-controller serverside-applied
networkpolicy.networking.k8s.io/argocd-application-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-applicationset-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-dex-server-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-notifications-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-redis-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-repo-server-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-server-network-policy serverside-applied
```

![Apply output part 2](screenshots/task02-05-apply-output-2.png)

*Part 2: the other ConfigMaps and Secrets, the Services, the six Deployments, the StatefulSet and the NetworkPolicies.*

#### Components ready (step 4)

```bash
kubectl wait --for=condition=Available deployment --all -n argocd --timeout=300s
kubectl rollout status statefulset/argocd-application-controller -n argocd --timeout=300s
kubectl get pods -n argocd
kubectl get crd | grep argoproj.io
```

```text
deployment.apps/argocd-applicationset-controller condition met
deployment.apps/argocd-dex-server condition met
deployment.apps/argocd-notifications-controller condition met
deployment.apps/argocd-redis condition met
deployment.apps/argocd-repo-server condition met
deployment.apps/argocd-server condition met
partitioned roll out complete: 1 new pods have been updated...
NAME                                                READY   STATUS    RESTARTS      AGE
argocd-application-controller-0                     1/1     Running   0             24m
argocd-applicationset-controller-86bcdc46cf-cvt4x   1/1     Running   0             24m
argocd-dex-server-7f65987db5-6wxfd                  1/1     Running   1 (66s ago)   24m
argocd-notifications-controller-6885f68ddd-8nlgx    1/1     Running   0             24m
argocd-redis-7d5d5cb5b6-zqxx4                       1/1     Running   0             24m
argocd-repo-server-7f4759f94-mxmcg                  1/1     Running   0             24m
argocd-server-777cfb8fc4-nnndm                      1/1     Running   0             24m
applications.argoproj.io      Namespaced   v1alpha1(storage)   2026-12-04T08:05:19Z
applicationsets.argoproj.io   Namespaced   v1alpha1(storage)   2026-12-04T08:05:19Z
appprojects.argoproj.io       Namespaced   v1alpha1(storage)   2026-12-04T08:05:19Z
```

![Pods running and CRDs](screenshots/task02-06-pods-running-and-crds.png)

*Seven Argo CD Pods are Running and the three CRDs `applications`, `applicationsets` and `appprojects` exist.*

#### Local settings applied (step 6)

```bash
kubectl get configmap argocd-cm -n argocd -o yaml | grep -E 'timeout.reconciliation|accounts.reviewer'
kubectl get configmap argocd-cm -n argocd -o yaml | grep 'health.argoproj.io_Application'
kubectl get configmap argocd-rbac-cm -n argocd -o yaml | grep -E 'policy.default|p, reviewer'
```

```text
  accounts.reviewer: login
  timeout.reconciliation: 60s
  timeout.reconciliation.jitter: 10s
  resource.customizations.health.argoproj.io_Application: |
    p, reviewer, applications, get, dso202/*, allow
    p, reviewer, projects, get, dso202, allow
    # p, reviewer, logs, get, dso202/*, allow
  policy.default: ""
```

![argocd-cm and argocd-rbac-cm settings](screenshots/task02-07-argocd-cm-settings.png)

*The polling interval, the reviewer account and the Application health check are present in `argocd-cm`, and the reviewer policies in `argocd-rbac-cm`, with the logs rule still commented out.*

#### Sign in and version (steps 5 and 6)

The port forward runs in its own terminal window:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

The initial admin password is read into a shell variable instead of being printed, so it does not appear on screen, and the variable is removed after use.

```bash
ADMIN_PW="$(argocd admin initial-password -n argocd | head -1)"
argocd login localhost:8080 --username admin --insecure --password "$ADMIN_PW"
unset ADMIN_PW
argocd version
```

```text
'admin:login' logged in successfully
Context 'localhost:8080' updated
argocd: v3.5.6+c2b1e30
  BuildDate: 2026-10-20T19:01:52Z
  GitCommit: c2b1e3017e2cec86b122172e861dcd026453ae44
  GitTreeState: clean
  GoVersion: go1.26.10
  Compiler: gc
  Platform: darwin/arm64
argocd-server: v3.5.6
  BuildDate: 2026-10-20T18:33:20Z
  GitCommit: c2b1e3017e2cec86b122172e861dcd026453ae44
  GitTreeState: clean
  GitTag: v3.5.6
  GoVersion: go1.26.10
  Compiler: gc
  Platform: linux/arm64
  Kustomize Version: v5.8.1 2026-02-09T16:15:27Z
  Helm Version: v4.2.1+gd591a19
  Kubectl Version: v0.36.1
  Jsonnet Version: v0.22.0
```

![argocd login and version](screenshots/task02-08-argocd-login-and-version.png)

*The admin login succeeds and both the command line tool and the server report v3.5.6.*

![Argo CD UI after sign in](screenshots/task02-09-argocd-ui-after-sign-in.png)

*The Argo CD web UI at `https://localhost:8080` after signing in as admin. It shows version v3.5.6 and no applications yet; the browser marks the page Not Secure because the server uses a self signed certificate.*

### Observation

The rendered output matched the brief before anything was applied: six Deployments, one StatefulSet, every namespaced object in `argocd`, and only `ghcr.io`, `public.ecr.aws` and `quay.io` images. Server side apply was used because the ApplicationSet CRD is too large for the annotation that client side apply writes. The three local settings and the reviewer policies are visible in the live ConfigMaps, which shows that the patches in Git were applied over the upstream manifest without copying it. Because the release tag and every setting are files in the repository, the installation is versioned and can be repeated exactly (principle 2).


## Task 3: AppProjects and the Root Application

### Goal

Two boundaries are created: the `platform` project for administrator level objects and the `dso202` project for the workloads. A single root Application is then the only Argo CD object created by hand; from this point every other project and Application is a file in `argocd/`.

### What was done

| File | Purpose |
|---|---|
| [bootstrap/root/platform-project.yaml](../bootstrap/root/platform-project.yaml) | Listing 6. The broad administrator project, applied by hand because the root belongs to it. |
| [bootstrap/root/root-app.yaml](../bootstrap/root/root-app.yaml) | Listing 7. The root Application, which watches `argocd/` on `main` with `recurse: true`, automated sync, prune and self heal. |
| [argocd/projects/dso202.yaml](../argocd/projects/dso202.yaml) | Listing 8. The workload project: one repository, the two `dso202-*` namespaces, no cluster scoped kinds and six namespaced kinds. |
| [bootstrap/argocd/repo-server-exec-timeout-patch.yaml](../bootstrap/argocd/repo-server-exec-timeout-patch.yaml) | A longer git fetch limit for the repo server, added because the first sync could not finish on a slow network (Problems Faced, item 4). |

`<github-username>` was replaced with `tandinomu` in the three listings, so the repository URL `https://github.com/tandinomu/dso202-gitops.git` is written identically everywhere. The files were committed and pushed to `main` before the root was applied, because the root reads `argocd/` from GitHub, not from the local folder.

### Commands and output

#### Whitelist compared with the chart (step 1)

```bash
helm template tasktracker charts/tasktracker -f environments/dev/values.yaml | grep '^kind:' | sort -u
sed -n '/clusterResourceWhitelist:/p; /namespaceResourceWhitelist:/,$p' argocd/projects/dso202.yaml
```

```text
kind: ConfigMap
kind: Deployment
kind: Service
kind: ServiceAccount
kind: StatefulSet
  clusterResourceWhitelist: []
  namespaceResourceWhitelist:
    - group: apps
      kind: Deployment
    - group: apps
      kind: StatefulSet
    - group: ""
      kind: Service
    - group: ""
      kind: ConfigMap
    - group: ""
      kind: ServiceAccount
    - group: batch
      kind: Job
```

![Whitelist compared with the chart kinds](screenshots/task03-01-whitelist-vs-chart-kinds.png)

*The chart renders five kinds, and each one is in the whitelist. The sixth entry, `Job`, is the PostSync smoke test added in Task 5. No cluster scoped kind is allowed.*

The final whitelist is exactly the one in Listing 8. No kind was added, because the chart renders no further namespaced kind; the database uses a `volumeClaimTemplate` inside the StatefulSet, so no separate `PersistentVolumeClaim` is rendered. `Namespace`, `ResourceQuota`, `LimitRange`, `Role`, `RoleBinding` and `SealedSecret` are absent, as the brief requires. In Task 6 the whitelist was widened by `ReplicaSet` and `Pod`, which the chart does not render but which Argo CD needs to show Pods and their logs (Problems Faced, item 8).

#### Root applied (step 4)

```bash
kubectl apply -f bootstrap/root
```

```text
appproject.argoproj.io/platform created
Warning: metadata.finalizers: "resources-finalizer.argocd.argoproj.io": prefer a domain-qualified finalizer name including a path (/) to avoid accidental conflicts with other finalizer writers
application.argoproj.io/root created
```

![bootstrap/root applied](screenshots/task03-02-apply-bootstrap-root.png)

*The `platform` project and the `root` Application are created. These are the last Argo CD objects created by hand.*

#### Repo server fetch limit

The root first stayed at `Unknown` with `context deadline exceeded`, because the repo server could not fetch the repository from GitHub within its 90 second limit on the slow network (Problems Faced, item 4). The patch was committed and pushed, and the Task 2 bootstrap was applied again:

```bash
kubectl apply -k bootstrap/argocd --server-side --force-conflicts 2>&1 | grep -E 'repo-server|Warning|error'
kubectl rollout status deployment/argocd-repo-server -n argocd --timeout=600s
kubectl get deployment argocd-repo-server -n argocd -o yaml | grep -A1 'name: ARGOCD_EXEC_TIMEOUT'
```

```text
serviceaccount/argocd-repo-server serverside-applied
service/argocd-repo-server serverside-applied
deployment.apps/argocd-repo-server serverside-applied
networkpolicy.networking.k8s.io/argocd-repo-server-network-policy serverside-applied
deployment "argocd-repo-server" successfully rolled out
        - name: ARGOCD_EXEC_TIMEOUT
          value: 10m
```

![Bootstrap applied again with the repo server limit](screenshots/task03-03-reapply-repo-server-timeout.png)

*The repo server runs with `ARGOCD_EXEC_TIMEOUT` set to `10m`. After a hard refresh the root synced within about a minute.*

#### Result (step 5)

```bash
kubectl get appproject,application -n argocd
argocd app get root
```

```text
NAME                              AGE
appproject.argoproj.io/default    160m
appproject.argoproj.io/dso202     19s
appproject.argoproj.io/platform   50m

NAME                           SYNC STATUS   HEALTH STATUS
application.argoproj.io/root   Synced        Healthy
Name:               argocd/root
Project:            platform
Server:             https://kubernetes.default.svc
Namespace:          argocd
URL:                https://localhost:8080/applications/root
Source:
- Repo:             https://github.com/tandinomu/dso202-gitops.git
  Target:           main
  Path:             argocd
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (a623456)
Health Status:      Healthy

GROUP        KIND        NAMESPACE  NAME    STATUS  HEALTH  HOOK  MESSAGE
argoproj.io  AppProject  argocd     dso202  Synced                appproject.argoproj.io/dso202 created
```

![Projects and the root Application](screenshots/task03-04-projects-and-root-synced.png)

*The three projects `default`, `dso202` and `platform` exist. The root is `Synced` to `main (a623456)` and `Healthy`, and its resource list contains the `dso202` AppProject with the message "created".*

```bash
argocd proj get dso202
```

```text
Name:                        dso202
Description:                 Task Tracker workloads for the dev and staging environments
Destinations:                https://kubernetes.default.svc,dso202-dev
                             https://kubernetes.default.svc,dso202-staging
Repositories:                https://github.com/tandinomu/dso202-gitops.git
Source Namespaces:           <none>
Scoped Repositories:         <none>
Allowed Cluster Resources:   <none>
Scoped Clusters:             <none>
Denied Namespaced Resources: <none>
Signature keys:              <none>
Orphaned Resources:          disabled
```

![argocd proj get dso202](screenshots/task03-05-argocd-proj-get-dso202.png)

*The `dso202` project allows one repository and the two `dso202-*` namespaces, and no cluster resources.*

![Root Application resource tree](screenshots/task03-06-root-resource-tree-ui.png)

*The root Application's resource tree in the UI: `root` is Synced and Healthy, and its only child is the `dso202` AppProject. No Application exists in the `default` project. The root is compared with `main (ccff920)`, while the last sync operation is still `a623456`, because the later commits changed only `docs/` and nothing under `argocd/`. The two "Author" rows of the status panel were hidden in the browser before the capture to keep an email address out of the report; nothing else on the page was changed.*

### Observation

The `dso202` project is 19 seconds old while `platform` is 50 minutes old, and it appears in the root's resource list with the message "created". This shows that it was created by the root from Git, not by hand. The root is `Healthy` straight away because `argocd/applications/` does not exist yet; adding a file there in Tasks 4 and 5 is how the next Applications are created. The `platform` project has to be applied by hand because the root Application belongs to it and cannot create the project it depends on (answer Q1 in the README).

## Task 4: Platform Layer and Sealed Secrets

### Goal

The platform layer is delivered through Argo CD: the Sealed Secrets controller, the two namespaces with the Assignment 2 quota, limits and RBAC, and the database credentials. The task proves that credentials can live in Git as encrypted `SealedSecret` objects, and that no plaintext value ever reached the repository.

### What was done

| File | Purpose |
|---|---|
| [argocd/applications/sealed-secrets.yaml](../argocd/applications/sealed-secrets.yaml) | Listing 9. Installs chart `sealed-secrets` 2.20.0 (controller 0.40.0) from its Helm repository in wave `-2`, named `sealed-secrets-controller`. |
| [platform/dev/namespace.yaml](../platform/dev/namespace.yaml), [platform/staging/namespace.yaml](../platform/staging/namespace.yaml) | Listing 11 and its staging copy. Each namespace carries `Prune=false`, so removing the file never deletes the namespace. |
| [platform/dev/tasktracker-credentials.sealed.yaml](../platform/dev/tasktracker-credentials.sealed.yaml), [platform/staging/tasktracker-credentials.sealed.yaml](../platform/staging/tasktracker-credentials.sealed.yaml) | The kubeseal output for each namespace, strict scope, with a comment header added above the generated content. |
| [argocd/applications/platform-dev.yaml](../argocd/applications/platform-dev.yaml), [argocd/applications/platform-staging.yaml](../argocd/applications/platform-staging.yaml) | Listing 10 and its staging copy, in wave `-1`. The staging copy differs only in the name, the path and the namespace. |

The quota, limits and RBAC files from Task 1 were already in `platform/dev/` and `platform/staging/`. The controller Application was pushed first, and the key was backed up before anything was sealed. The namespaces, the sealed credentials and the two platform Applications followed in three commits pushed together.

**How the plaintext inputs were created.** The brief asks for `secrets-plain/dev.env` and `secrets-plain/staging.env` to be typed in a text editor, so that the values stay out of the shell history. Instead, a short shell command generated a random 24 character password (letters and digits) for each environment into shell variables and wrote the four `KEY=value` lines with `printf`. No password was shown on screen or written to the shell history, which meets the same aim. Both files were set to mode 600, and a private copy of the username and both passwords was stored outside the repository in `../dso202-keys/` with mode 600. Before sealing, the files were checked without printing any value: the four key names were present, `DB_USER` matched `POSTGRES_USER`, `DB_PASSWORD` matched `POSTGRES_PASSWORD`, and the dev and staging passwords were different.

### Commands and output

#### Controller installed through Git (step 1)

```bash
kubectl get applications -n argocd
kubectl get pods -n sealed-secrets
kubectl get crd sealedsecrets.bitnami.com
kubectl get application sealed-secrets -n argocd -o yaml | grep -m2 -E '^ +(chart|targetRevision):'
kubectl get deploy sealed-secrets-controller -n sealed-secrets -o yaml | grep 'image:'
```

```text
NAME             SYNC STATUS   HEALTH STATUS
root             Synced        Healthy
sealed-secrets   Synced        Healthy
NAME                                        READY   STATUS    RESTARTS   AGE
sealed-secrets-controller-7ccb7c679-rzgbp   1/1     Running   0          5m1s
NAME                        SCOPE        VERSIONS            CREATED AT
sealedsecrets.bitnami.com   Namespaced   v1alpha1(storage)   2026-12-04T11:27:18Z
    chart: sealed-secrets
    targetRevision: 2.20.0
        image: docker.io/bitnami/sealed-secrets-controller:0.40.0
```

![Sealed Secrets controller installed](screenshots/task04-01-sealed-secrets-controller.png)

*The `sealed-secrets` Application is Synced and Healthy, the controller Pod runs, the CRD exists, and the chart is pinned to 2.20.0 with controller image 0.40.0.*

A watch on the Applications (`kubectl get applications -n argocd -w --output-watch-events`) was started in the background before the push. Its output was written to a file and copied into the repository folder as `task04-apps-watch.log`, which is ignored by Git:

```bash
cat task04-apps-watch.log
```

```text
EVENT      NAME   SYNC STATUS   HEALTH STATUS
ADDED      root   Synced        Healthy
MODIFIED   root   Synced        Healthy
MODIFIED   root   Synced        Healthy
MODIFIED   root   OutOfSync     Healthy
MODIFIED   root   OutOfSync     Healthy
MODIFIED   root   OutOfSync     Healthy
ADDED      sealed-secrets
MODIFIED   root             OutOfSync     Healthy
MODIFIED   root             OutOfSync     Healthy
MODIFIED   root             Synced        Progressing
MODIFIED   root             Synced        Progressing
MODIFIED   sealed-secrets
MODIFIED   sealed-secrets
MODIFIED   sealed-secrets   OutOfSync     Missing
MODIFIED   root             Synced        Healthy
MODIFIED   sealed-secrets   OutOfSync     Missing
MODIFIED   sealed-secrets   OutOfSync     Missing
MODIFIED   sealed-secrets   OutOfSync     Missing
MODIFIED   sealed-secrets   OutOfSync     Progressing
MODIFIED   sealed-secrets   Synced        Progressing
MODIFIED   root             Synced        Progressing
MODIFIED   sealed-secrets   Synced        Progressing
MODIFIED   root             Synced        Progressing
MODIFIED   root             Synced        Progressing
MODIFIED   sealed-secrets   Synced        Progressing
MODIFIED   sealed-secrets   Synced        Progressing
MODIFIED   root             Synced        Progressing
MODIFIED   sealed-secrets   Synced        Healthy
MODIFIED   root             Synced        Healthy
```

![Root creates the sealed-secrets Application](screenshots/task04-02-root-creates-sealed-secrets-watch.png)

*The root turns OutOfSync when the new file arrives, the `sealed-secrets` Application is ADDED, then moves from Missing to Progressing to Healthy, and the root returns to Synced and Healthy.*

#### Sealing key backup (step 2)

```bash
mkdir -p ../dso202-keys
kubectl get secret -n sealed-secrets -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml \
  > ../dso202-keys/sealing-key.backup.yaml
chmod 600 ../dso202-keys/sealing-key.backup.yaml
kubectl get secret -n sealed-secrets -l sealedsecrets.bitnami.com/sealed-secrets-key
ls -l ../dso202-keys/
```

```text
>   > ../dso202-keys/sealing-key.backup.yaml
NAME                      TYPE                DATA   AGE
sealed-secrets-keykcmmh   kubernetes.io/tls   2      2m8s
total 16
-rw-------  1 macbookairm4chip  staff  7096  4 Dec 17:33 sealing-key.backup.yaml
```

![Key backup and permissions](screenshots/task04-03-key-backup-permissions.png)

*One sealing key exists, and the backup is stored outside the repository with mode `-rw-------`. Its contents are never shown.*

#### Sealing (step 4)

```bash
export SEALED_SECRETS_CONTROLLER_NAMESPACE=sealed-secrets
kubectl create secret generic tasktracker-credentials \
  --namespace dso202-dev \
  --from-env-file=secrets-plain/dev.env \
  --dry-run=client -o yaml \
  | kubeseal --format yaml \
  > platform/dev/tasktracker-credentials.sealed.yaml
kubectl create secret generic tasktracker-credentials \
  --namespace dso202-staging \
  --from-env-file=secrets-plain/staging.env \
  --dry-run=client -o yaml \
  | kubeseal --format yaml \
  > platform/staging/tasktracker-credentials.sealed.yaml
ls -l platform/dev/*.sealed.yaml platform/staging/*.sealed.yaml
```

```text
>   --namespace dso202-dev \
>   --from-env-file=secrets-plain/dev.env \
>   --dry-run=client -o yaml \
>   | kubeseal --format yaml \
pipe>   > platform/dev/tasktracker-credentials.sealed.yaml
>   --namespace dso202-staging \
>   --from-env-file=secrets-plain/staging.env \
>   --dry-run=client -o yaml \
>   | kubeseal --format yaml \
pipe>   > platform/staging/tasktracker-credentials.sealed.yaml
-rw-r--r--  1 macbookairm4chip  staff  3231  4 Dec 17:58 platform/dev/tasktracker-credentials.sealed.yaml
-rw-r--r--  1 macbookairm4chip  staff  3239  4 Dec 17:58 platform/staging/tasktracker-credentials.sealed.yaml
```

![Sealing dev and staging](screenshots/task04-04-seal-dev-and-staging.png)

*Each environment is sealed for its own namespace. The plaintext Secret only passes through the pipe and is never written to disk.*

After both files existed, the plaintext inputs were deleted:

```bash
rm secrets-plain/*.env
ls -la secrets-plain/
```

```text
total 0
drwxr-xr-x@  2 macbookairm4chip  staff   64  4 Dec 18:07 .
drwxr-xr-x@ 16 macbookairm4chip  staff  512  4 Dec 17:54 ..
```

![Plaintext inputs deleted](screenshots/task04-09-plaintext-inputs-deleted.png)

*`secrets-plain/` is empty. The deletion was done after the history search in step 7, which needed the values.*

#### Result (step 6)

```bash
kubectl get applications -n argocd
kubectl get namespaces | grep dso202
kubectl get sealedsecret -n dso202-dev
kubectl get sealedsecret -n dso202-staging
```

```text
NAME               SYNC STATUS   HEALTH STATUS
platform-dev       Synced        Healthy
platform-staging   Synced        Healthy
root               Synced        Healthy
sealed-secrets     Synced        Healthy
dso202-dev           Active   2m59s
dso202-staging       Active   2m59s
NAME                      STATUS   SYNCED   AGE
tasktracker-credentials            True     3m1s
NAME                      STATUS   SYNCED   AGE
tasktracker-credentials            True     3m3s
```

![Platform Applications, namespaces and SealedSecrets](screenshots/task04-05-platform-apps-namespaces-sealedsecrets.png)

*Both `platform-*` Applications are Synced and Healthy, both namespaces exist, and each SealedSecret reports `SYNCED True`.*

```bash
kubectl describe secret tasktracker-credentials -n dso202-dev
kubectl describe secret tasktracker-credentials -n dso202-staging
```

```text
Name:         tasktracker-credentials
Namespace:    dso202-dev
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
DB_PASSWORD:        24 bytes
DB_USER:            8 bytes
POSTGRES_PASSWORD:  24 bytes
POSTGRES_USER:      8 bytes
Name:         tasktracker-credentials
Namespace:    dso202-staging
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
DB_PASSWORD:        24 bytes
DB_USER:            8 bytes
POSTGRES_PASSWORD:  24 bytes
POSTGRES_USER:      8 bytes
```

![Secret key names and sizes](screenshots/task04-06-describe-secret-keys-only.png)

*The Secret exists in both namespaces with the four keys. Only key names and sizes are shown, never values.*

```bash
kubectl get resourcequota,limitrange -n dso202-dev
kubectl get resourcequota,limitrange -n dso202-staging
kubectl get role,rolebinding,serviceaccount -n dso202-dev | grep dso202
```

```text
NAME                         REQUEST                                                LIMIT                                   AGE
resourcequota/dso202-quota   pods: 0/6, requests.cpu: 0/1, requests.memory: 0/1Gi   limits.cpu: 0/2, limits.memory: 0/2Gi   3m14s

NAME                           CREATED AT
limitrange/dso202-limitrange   2026-12-04T12:03:20Z
NAME                         REQUEST                                                LIMIT                                   AGE
resourcequota/dso202-quota   pods: 0/6, requests.cpu: 0/1, requests.memory: 0/1Gi   limits.cpu: 0/2, limits.memory: 0/2Gi   3m16s

NAME                           CREATED AT
limitrange/dso202-limitrange   2026-12-04T12:03:20Z
role.rbac.authorization.k8s.io/dso202-pod-and-service-reader   2026-12-04T12:03:20Z
rolebinding.rbac.authorization.k8s.io/dso202-viewer-binding   Role/dso202-pod-and-service-reader   3m19s
serviceaccount/dso202-viewer   3m19s
```

![Quota, limits and RBAC](screenshots/task04-07-quota-limits-rbac.png)

*The Assignment 2 quota (with pods raised to 6), the LimitRange and the read only RBAC objects are in place, delivered by Argo CD.*

#### No plaintext in Git (step 7)

Every one of the eight values (four keys in each environment) was searched for in the whole history. The loop reads each value from the plaintext file into a variable, so no value is printed. The tested keys were `DB_USER`, `DB_PASSWORD`, `POSTGRES_USER` and `POSTGRES_PASSWORD` for dev and for staging.

```bash
for e in dev staging; do while IFS='=' read -r k v; do \
  printf '%-8s %-18s lines found: ' $e $k; git log -p --all -S"$v" | head | wc -l; \
  done < secrets-plain/$e.env; done
git status --short --ignored
kubectl get secret tasktracker-credentials -n dso202-dev -o jsonpath='{.metadata.ownerReferences[0].kind}{"\n"}'
```

```text
for while>   printf '%-8s %-18s lines found: ' $e $k; git log -p --all -S"$v" | head | wc -l; \
for while>   done < secrets-plain/$e.env; done
dev      DB_USER            lines found:        0
dev      DB_PASSWORD        lines found:        0
dev      POSTGRES_USER      lines found:        0
dev      POSTGRES_PASSWORD  lines found:        0
staging  DB_USER            lines found:        0
staging  DB_PASSWORD        lines found:        0
staging  POSTGRES_USER      lines found:        0
staging  POSTGRES_PASSWORD  lines found:        0
?? docs/screenshots/task04-01-sealed-secrets-controller.png
?? docs/screenshots/task04-02-root-creates-sealed-secrets-watch.png
?? docs/screenshots/task04-03-key-backup-permissions.png
?? docs/screenshots/task04-04-seal-dev-and-staging.png
?? docs/screenshots/task04-05-platform-apps-namespaces-sealedsecrets.png
?? docs/screenshots/task04-06-describe-secret-keys-only.png
?? docs/screenshots/task04-07-quota-limits-rbac.png
?? docs/screenshots/task04-08-no-plaintext-in-git-history.png
!! .DS_Store
!! argocd-apply.log
!! argocd/.DS_Store
!! secrets-plain/
!! task04-apps-watch.log
SealedSecret
```

![No plaintext value in the Git history](screenshots/task04-08-no-plaintext-in-git-history.png)

*All eight searches return 0 lines. `secrets-plain/` is listed as ignored, and the Secret in `dso202-dev` is owned by its SealedSecret, which shows it was created by the controller.*

As a control, the same search for the string `tasktracker-credentials`, which is in the history, returned 10 lines, so the zero results are real and not a broken search.

### Observation

The controller was installed by committing one file: the root created the `sealed-secrets` Application within a minute, and the Application pulled the pinned chart from its Helm repository. The sealed files can be decrypted only by this cluster's controller and only as `tasktracker-credentials` in their own namespace (strict scope), so a copy sealed for dev is useless in staging. Because the private key exists only in the cluster and in the backup outside the repository, the backup is the one piece of state that Git cannot recreate; Task 9 depends on it (answer Q2 in the README).

## Task 5: Deliver the Workloads to dev and staging

### Goal

The Helm chart is connected to both environments through two Applications that differ only where the promotion rules differ. The task shows ordering (sync waves), verification (a PostSync hook) and status reporting (health), and the approval gate between dev and staging.

### What was done

| File | Purpose |
|---|---|
| [charts/tasktracker/templates/smoke-test-job.yaml](../charts/tasktracker/templates/smoke-test-job.yaml) | Listing 13. A PostSync Job that calls `GET /api/tasks` on `tasktracker-backend`, the backend Service this chart renders (the listing's `backend-svc` was replaced). |
| [argocd/applications/tasktracker-dev.yaml](../argocd/applications/tasktracker-dev.yaml) | Listing 14. Follows `main`, automated sync with prune and self heal, project `dso202`. |
| [argocd/applications/tasktracker-staging.yaml](../argocd/applications/tasktracker-staging.yaml) | Listing 15. Pinned to tag `v1.0.0`, no automated block, so every change waits for a manual sync. |

The smoke test was committed and pushed, and the annotated tag `v1.0.0` was created on that commit and pushed. The two Applications were committed afterwards, so the tag holds the chart, the smoke test and both values files. The two Applications differ in four places, each explained in their comments: `targetRevision` (`main` against `v1.0.0`), the values file, the destination namespace, and the sync policy (automated against manual).

### Commands and output

#### Baseline tag (step 2)

```bash
git log --oneline -3
git ls-remote --tags origin
git ls-tree -r --name-only v1.0.0 | grep -E 'smoke-test|environments/'
```

```text
0bf4e5b (HEAD -> main, tag: v1.0.0, origin/main, origin/HEAD) Add PostSync smoke test that calls the backend through its Service
b12b9d7 Add Task 4 evidence for the platform layer and Sealed Secrets
3200905 Add Task 4 screenshots
5ca3eabc179ade2c6c7b8bb3840003890119e55f	refs/tags/v1.0.0
0bf4e5b316899178a36407cd07c2df0c924da18e	refs/tags/v1.0.0^{}
charts/tasktracker/templates/smoke-test-job.yaml
environments/dev/values.yaml
environments/staging/values.yaml
```

![Tag v1.0.0](screenshots/task05-01-tag-v1-0-0.png)

*The annotated tag `v1.0.0` is on GitHub and points to commit `0bf4e5b`, which contains the smoke test and both values files.*

#### Dev deploys in wave order (step 4)

Watches on the Applications and on the dev Pods were started before the push, with a timestamp added to every line (`kubectl get pods -n dso202-dev -w --output-watch-events`, saved to `task05-dev-pods-watch.log`, ignored by Git).

```bash
kubectl get applications -n argocd
grep -E 'ADDED|1/1|Completed' task05-dev-pods-watch.log
```

```text
NAME                  SYNC STATUS   HEALTH STATUS
platform-dev          Synced        Healthy
platform-staging      Synced        Healthy
root                  Synced        Healthy
sealed-secrets        Synced        Healthy
tasktracker-dev       Synced        Healthy
tasktracker-staging   OutOfSync     Missing
18:22:02 ADDED      tasktracker-database-0   0/1     Pending   0          0s
18:26:01 MODIFIED   tasktracker-database-0   1/1     Running             0          3m59s
18:26:01 MODIFIED   tasktracker-database-0   1/1     Running             0          3m59s
18:26:01 ADDED      tasktracker-backend-f6d8bbc87-vdd8f   0/1     Pending             0          0s
18:27:06 MODIFIED   tasktracker-backend-f6d8bbc87-vdd8f   1/1     Running             0          65s
18:27:06 ADDED      tasktracker-frontend-6c5874f79f-z28fx   0/1     Pending             0          0s
18:28:17 MODIFIED   tasktracker-frontend-6c5874f79f-z28fx   1/1     Running             0          71s
18:28:17 MODIFIED   tasktracker-frontend-6c5874f79f-z28fx   1/1     Running             0          71s
18:28:17 ADDED      tasktracker-smoke-test-mt7fx            0/1     Pending             0          0s
18:28:36 MODIFIED   tasktracker-smoke-test-mt7fx            1/1     Running             0          19s
18:28:36 MODIFIED   tasktracker-smoke-test-mt7fx            0/1     Completed           0          19s
18:28:37 MODIFIED   tasktracker-smoke-test-mt7fx            0/1     Completed           0          20s
18:28:37 MODIFIED   tasktracker-smoke-test-mt7fx            0/1     Completed           0          20s
18:28:38 MODIFIED   tasktracker-smoke-test-mt7fx            0/1     Completed           0          21s
```

![Dev Pod creation order](screenshots/task05-02-dev-pod-creation-order.png)

*The database Pod becomes ready at 18:26:01 and the backend Pod is created in the same second; the backend becomes ready at 18:27:06 and the frontend is created; the frontend becomes ready at 18:28:17 and the smoke test starts, completing at 18:28:36.*

```bash
kubectl get job -n dso202-dev
kubectl logs job/tasktracker-smoke-test -n dso202-dev | sed 's/},{/},\n{/g'; echo
```

```text
NAME                     STATUS     COMPLETIONS   DURATION   AGE
tasktracker-smoke-test   Complete   1/1           21s        92s
[{"id":1,"title":"Set up kind cluster","description":"Bring up the local cluster from Practical 1","status":"done","created_at":"2026-12-04T12:25:56.466Z"},
{"id":2,"title":"Write namespace manifest","description":"One namespace for all assignment resources","status":"in_progress","created_at":"2026-12-04T12:25:56.466Z"},
{"id":3,"title":"Wire ConfigMap and Secret","description":"DB_* and POSTGRES_* must carry matching values","status":"pending","created_at":"2026-12-04T12:25:56.466Z"}]
```

![Smoke test Job and log](screenshots/task05-03-smoke-test-job-and-log.png)

*The Job completed in 21 seconds on its first attempt. Its log is the JSON list returned by `GET /api/tasks`, which proves the backend, its Service and the database work together. The `sed` only adds a line break between tasks for readability.*

```bash
argocd app get tasktracker-dev
```

```text
Name:               argocd/tasktracker-dev
Project:            dso202
Server:             https://kubernetes.default.svc
Namespace:          dso202-dev
URL:                https://localhost:8080/applications/tasktracker-dev
Source:
- Repo:             https://github.com/tandinomu/dso202-gitops.git
  Target:           main
  Path:             charts/tasktracker
  Helm Values:      ../../environments/dev/values.yaml
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (3a573bb)
Health Status:      Healthy

GROUP  KIND            NAMESPACE   NAME                    STATUS     HEALTH   HOOK      MESSAGE
       ServiceAccount  dso202-dev  tasktracker             Synced                        serviceaccount/tasktracker created
       ConfigMap       dso202-dev  tasktracker-database    Synced                        configmap/tasktracker-database created
       ConfigMap       dso202-dev  tasktracker-frontend    Synced                        configmap/tasktracker-frontend created
       ConfigMap       dso202-dev  tasktracker-backend     Synced                        configmap/tasktracker-backend created
       Service         dso202-dev  tasktracker-database    Synced     Healthy            service/tasktracker-database created
       Service         dso202-dev  tasktracker-frontend    Synced     Healthy            service/tasktracker-frontend created
       Service         dso202-dev  tasktracker-backend     Synced     Healthy            service/tasktracker-backend created
apps   StatefulSet     dso202-dev  tasktracker-database    Synced     Healthy            statefulset rolling update complete 1 pods at revision tasktracker-database-648868995b...
apps   Deployment      dso202-dev  tasktracker-backend     Synced     Healthy            deployment.apps/tasktracker-backend created
apps   Deployment      dso202-dev  tasktracker-frontend    Synced     Healthy            deployment.apps/tasktracker-frontend created
batch  Job             dso202-dev  tasktracker-smoke-test  Succeeded  Synced   PostSync  Reached expected number of succeeded pods
```

![argocd app get tasktracker-dev](screenshots/task05-04-argocd-app-get-dev.png)

*Dev is `Synced to main (3a573bb)` and `Healthy`, with automated sync and prune. The smoke test is listed as a `PostSync` hook that `Succeeded`.*

#### CRUD cycle in dev (step 4)

The frontend reads `BACKEND_URL` from `config.js` and calls the backend directly from the browser. In the cluster that value is `http://tasktracker-backend:8080`, which a browser on the host cannot resolve, so the page loads at `http://localhost:30080` but cannot list tasks. Assignment 1 met the same limit and tested the CRUD cycle with `curl` through a port forwarded backend; the same method was used here, with host port 8082 because 8080 is taken by the Argo CD port forward:

```bash
kubectl port-forward -n dso202-dev svc/tasktracker-backend 8082:8080
```

```bash
curl -s -X POST http://localhost:8082/api/tasks -H 'Content-Type: application/json' -d '{"title":"GitOps CRUD check","description":"created in dev"}'; echo
curl -s http://localhost:8082/api/tasks | sed 's/},{/},\n{/g'; echo
```

```text
{"id":4,"title":"GitOps CRUD check","description":"created in dev","status":"pending","created_at":"2026-12-04T12:30:59.822Z"}
[{"id":1,"title":"Set up kind cluster","description":"Bring up the local cluster from Practical 1","status":"done","created_at":"2026-12-04T12:25:56.466Z"},
{"id":2,"title":"Write namespace manifest","description":"One namespace for all assignment resources","status":"in_progress","created_at":"2026-12-04T12:25:56.466Z"},
{"id":3,"title":"Wire ConfigMap and Secret","description":"DB_* and POSTGRES_* must carry matching values","status":"pending","created_at":"2026-12-04T12:25:56.466Z"},
{"id":4,"title":"GitOps CRUD check","description":"created in dev","status":"pending","created_at":"2026-12-04T12:30:59.822Z"}]
```

![CRUD create and read](screenshots/task05-05-dev-crud-create-read.png)

*Create returns the new task with id 4 and status `pending`, and the list now contains it.*

```bash
curl -s -X PUT http://localhost:8082/api/tasks/4 -H 'Content-Type: application/json' -d '{"status":"done"}'; echo
curl -s -X DELETE http://localhost:8082/api/tasks/4 -o /dev/null -w 'DELETE status: %{http_code}\n'
curl -s http://localhost:8082/api/tasks | sed 's/},{/},\n{/g'; echo
```

```text
{"id":4,"title":"GitOps CRUD check","description":"created in dev","status":"done","created_at":"2026-12-04T12:30:59.822Z"}
DELETE status: 204
[{"id":1,"title":"Set up kind cluster","description":"Bring up the local cluster from Practical 1","status":"done","created_at":"2026-12-04T12:25:56.466Z"},
{"id":2,"title":"Write namespace manifest","description":"One namespace for all assignment resources","status":"in_progress","created_at":"2026-12-04T12:25:56.466Z"},
{"id":3,"title":"Wire ConfigMap and Secret","description":"DB_* and POSTGRES_* must carry matching values","status":"pending","created_at":"2026-12-04T12:25:56.466Z"}]
```

![CRUD update and delete](screenshots/task05-06-dev-crud-update-delete.png)

*Update changes the status to `done`, delete returns `204`, and the task is gone from the list.*

![tasktracker-dev resource tree](screenshots/task05-07-dev-resource-tree-ui.png)

*The `tasktracker-dev` resource tree: three ConfigMaps, three Services, the ServiceAccount, two Deployments, the StatefulSet and the smoke test Job, all Synced and Healthy. The two "Author" rows of the status panel were hidden in the browser before the capture to keep an email address out of the report.*

#### Staging and the root before and after the first sync (step 5)

```bash
kubectl get applications -n argocd
argocd app get root | grep -E 'Sync Status|Health Status|tasktracker-staging'
argocd app get tasktracker-staging
```

```text
NAME                  SYNC STATUS   HEALTH STATUS
platform-dev          Synced        Healthy
platform-staging      Synced        Healthy
root                  Synced        Healthy
sealed-secrets        Synced        Healthy
tasktracker-dev       Synced        Healthy
tasktracker-staging   OutOfSync     Missing
Sync Status:        Synced to main (3a573bb)
Health Status:      Healthy
argoproj.io  Application  argocd     tasktracker-staging  Synced  Missing        application.argoproj.io/tasktracker-staging unchanged
Name:               argocd/tasktracker-staging
Project:            dso202
Server:             https://kubernetes.default.svc
Namespace:          dso202-staging
URL:                https://localhost:8080/applications/tasktracker-staging
Source:
- Repo:             https://github.com/tandinomu/dso202-gitops.git
  Target:           v1.0.0
  Path:             charts/tasktracker
  Helm Values:      ../../environments/staging/values.yaml
SyncWindow:         Sync Allowed
Sync Policy:        Manual
Sync Status:        OutOfSync from v1.0.0 (0bf4e5b)
Health Status:      Missing

GROUP  KIND            NAMESPACE       NAME                  STATUS     HEALTH   HOOK  MESSAGE
       ConfigMap       dso202-staging  tasktracker-backend   OutOfSync  Missing
       ConfigMap       dso202-staging  tasktracker-database  OutOfSync  Missing
       ConfigMap       dso202-staging  tasktracker-frontend  OutOfSync  Missing
       Service         dso202-staging  tasktracker-backend   OutOfSync  Missing
       Service         dso202-staging  tasktracker-database  OutOfSync  Missing
       Service         dso202-staging  tasktracker-frontend  OutOfSync  Missing
       ServiceAccount  dso202-staging  tasktracker           OutOfSync  Missing
apps   Deployment      dso202-staging  tasktracker-backend   OutOfSync  Missing
apps   Deployment      dso202-staging  tasktracker-frontend  OutOfSync  Missing
apps   StatefulSet     dso202-staging  tasktracker-database  OutOfSync  Missing
```

![Before the first staging sync](screenshots/task05-08-before-staging-sync.png)

*Before the sync, staging is `OutOfSync` and `Missing` and every resource is `Missing`. The root lists the staging child as `Missing`, but its own health is `Healthy`.*

```bash
argocd app sync tasktracker-staging --timeout 900 | tail -16
```

```text
Finished:           2026-12-04 18:34:41 +0600 +06
Duration:           35s
Message:            successfully synced (no more tasks)

GROUP  KIND            NAMESPACE       NAME                    STATUS     HEALTH   HOOK      MESSAGE
       ServiceAccount  dso202-staging  tasktracker             Synced                        serviceaccount/tasktracker created
       ConfigMap       dso202-staging  tasktracker-database    Synced                        configmap/tasktracker-database created
       ConfigMap       dso202-staging  tasktracker-frontend    Synced                        configmap/tasktracker-frontend created
       ConfigMap       dso202-staging  tasktracker-backend     Synced                        configmap/tasktracker-backend created
       Service         dso202-staging  tasktracker-frontend    Synced     Healthy            service/tasktracker-frontend created
       Service         dso202-staging  tasktracker-database    Synced     Healthy            service/tasktracker-database created
       Service         dso202-staging  tasktracker-backend     Synced     Healthy            service/tasktracker-backend created
apps   StatefulSet     dso202-staging  tasktracker-database    Synced     Healthy            statefulset rolling update complete 1 pods at revision tasktracker-database-648868995b...
apps   Deployment      dso202-staging  tasktracker-backend     Synced     Healthy            deployment.apps/tasktracker-backend created
apps   Deployment      dso202-staging  tasktracker-frontend    Synced     Healthy            deployment.apps/tasktracker-frontend created
batch  Job             dso202-staging  tasktracker-smoke-test  Succeeded  Synced   PostSync  Reached expected number of succeeded pods
```

The output above was captured as text from the terminal at the time of the sync (see Problems Faced, item 7). The same sync is shown below from the Application's recorded operation:

```bash
argocd app get tasktracker-staging --show-operation | grep -vE '^(GROUP|apps|batch|  +)|^ +[A-Z]'
```

```text
Name:               argocd/tasktracker-staging
Project:            dso202
Server:             https://kubernetes.default.svc
Namespace:          dso202-staging
URL:                https://localhost:8080/applications/tasktracker-staging
Source:
- Repo:             https://github.com/tandinomu/dso202-gitops.git
SyncWindow:         Sync Allowed
Sync Policy:        Manual
Sync Status:        Synced to v1.0.0 (0bf4e5b)
Health Status:      Healthy

Operation:          Sync
Sync Revision:      0bf4e5b316899178a36407cd07c2df0c924da18e
Phase:              Succeeded
Start:              2026-12-04 18:34:06 +0600 +06
Finished:           2026-12-04 18:34:41 +0600 +06
Duration:           35s
Message:            successfully synced (no more tasks)
```

![Result of the first staging sync](screenshots/task05-09-staging-first-sync-result.png)

*The first sync of staging succeeded in 35 seconds at revision `0bf4e5b` (tag `v1.0.0`). Staging is now `Synced` and `Healthy`.*

```bash
kubectl get applications -n argocd
argocd app get root | grep -E 'Sync Status|Health Status|tasktracker-staging'
grep -E 'ADDED|1/1|Completed' task05-staging-pods-watch.log | awk '!seen[$3$4$5]++'
```

```text
NAME                  SYNC STATUS   HEALTH STATUS
platform-dev          Synced        Healthy
platform-staging      Synced        Healthy
root                  Synced        Healthy
sealed-secrets        Synced        Healthy
tasktracker-dev       Synced        Healthy
tasktracker-staging   Synced        Healthy
Sync Status:        Synced to main (3a573bb)
Health Status:      Healthy
argoproj.io  Application  argocd     tasktracker-staging  Synced  Healthy        application.argoproj.io/tasktracker-staging unchanged
18:34:06 ADDED      tasktracker-database-0   0/1     Pending   0          0s
18:34:16 MODIFIED   tasktracker-database-0   1/1     Running             0          10s
18:34:16 ADDED      tasktracker-backend-f6d8bbc87-lhhrn   0/1     Pending             0          0s
18:34:22 MODIFIED   tasktracker-backend-f6d8bbc87-lhhrn   1/1     Running             0          6s
18:34:22 ADDED      tasktracker-frontend-6c5874f79f-xxwp4   0/1     Pending             0          0s
18:34:28 MODIFIED   tasktracker-frontend-6c5874f79f-xxwp4   1/1     Running             0          6s
18:34:28 ADDED      tasktracker-smoke-test-f89qj            0/1     Pending             0          0s
18:34:39 MODIFIED   tasktracker-smoke-test-f89qj            1/1     Running             0          11s
18:34:39 MODIFIED   tasktracker-smoke-test-f89qj            0/1     Completed           0          11s
```

![After the first staging sync](screenshots/task05-10-after-staging-sync.png)

*Every Application is now `Synced` and `Healthy`, the root lists the staging child as `Healthy`, and the staging Pods were created in the same wave order: database, backend, frontend, then the smoke test.*

```bash
kubectl port-forward -n dso202-staging svc/tasktracker-frontend 8081:8080
```

```bash
kubectl get svc -n dso202-staging
curl -s -o /dev/null -w 'staging frontend on 8081: HTTP %{http_code}\n' http://localhost:8081/
curl -s http://localhost:8081/ | grep -o '<title>.*</title>'
```

```text
NAME                   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)          AGE
tasktracker-backend    ClusterIP   10.96.233.91   <none>        8080/TCP         88s
tasktracker-database   ClusterIP   10.96.95.162   <none>        5432/TCP         88s
tasktracker-frontend   NodePort    10.96.135.51   <none>        8080:30081/TCP   88s
staging frontend on 8081: HTTP 200
<title>Field Log — Task Tracker</title>
```

![Staging Service and port forward](screenshots/task05-11-staging-svc-and-port-forward.png)

*The staging frontend Service is a NodePort on 30081, which the kind configuration does not map, so it is reached through a port forward on `http://localhost:8081`.*

### Observation

Dev deployed itself about seven minutes after the push, most of it spent pulling the three images, and the Pod timestamps follow the waves exactly: each tier is created only when the previous one is ready, and the smoke test runs last. Staging stayed `OutOfSync` and `Missing` until a person synchronised it, which is the approval gate between the environments; once the images were cached, its whole sync took 35 seconds. The brief expects the root to stay not `Healthy` until staging is synced once. On Argo CD v3.5.6 the root listed the staging child as `Missing` but reported itself `Healthy`, because a `Missing` resource is not counted against the parent's health; the root was `Progressing` while dev was still deploying, so the restored health check does pass a child's health upward. This is recorded as observed rather than forced.

## Task 6: Access Control for Argo CD Users

### Goal

A second, read only Argo CD user is proven to see only the workload project and to be refused everything else, and its permission is then widened by exactly one rule: reading logs. The task shows that Argo CD RBAC is separate from Kubernetes RBAC.

### What was done

| File | Change |
|---|---|
| [bootstrap/argocd/argocd-rbac-cm-patch.yaml](../bootstrap/argocd/argocd-rbac-cm-patch.yaml) | The line `p, reviewer, logs, get, dso202/*, allow` was enabled by removing its leading `#`. Nothing else changed. |
| [argocd/projects/dso202.yaml](../argocd/projects/dso202.yaml) | `ReplicaSet` and `Pod` were added to the namespaced whitelist, with a comment, so that Pods appear in the resource tree and their logs can be read (Problems Faced, item 8). |

The `reviewer` account was declared in Task 2 (Listing 4) with read access to the `dso202` project only (Listing 5). Its password was generated at random into a shell variable, passed to `argocd account update-password` together with the admin password, and stored outside the repository in `../dso202-keys/argocd-reviewer-password.txt` with mode 600, so neither password appears on screen. The reviewer signed in under its own CLI context, `reviewer`, and in a separate, isolated browser window, so the admin session was never overwritten.

### Commands and output

#### Account and password (steps 1 and 2)

```bash
argocd account list
ADMIN_PW="$(argocd admin initial-password -n argocd | head -1)"
REVIEWER_PW="$(LC_ALL=C tr -dc 'A-Za-z0-9' < /dev/urandom | head -c 20)"
umask 077; printf 'reviewer=%s\n' "$REVIEWER_PW" > ../dso202-keys/argocd-reviewer-password.txt
argocd account update-password --account reviewer --current-password "$ADMIN_PW" --new-password "$REVIEWER_PW"
unset ADMIN_PW
ls -l ../dso202-keys/argocd-reviewer-password.txt
```

```text
NAME      ENABLED  CAPABILITIES
admin     true     login
reviewer  true     login
Password updated
-rw-------  1 macbookairm4chip  staff  30  4 Dec 18:49 ../dso202-keys/argocd-reviewer-password.txt
```

![Account list and reviewer password](screenshots/task06-01-account-list-and-reviewer-password.png)

*Two accounts exist, `admin` and `reviewer`. The reviewer password is set without being shown, and its copy is readable by the owner only.*

#### Permission tests (step 3)

The `app list` output is reduced to six columns and the denial to its message, so that no line wraps; both changes are visible in the commands.

```bash
argocd login localhost:8080 --username reviewer --insecure --name reviewer --password "$REVIEWER_PW"
argocd --argocd-context reviewer app list | awk '{print $1, $4, $5, $6, $7, $NF}' | column -t
argocd --argocd-context reviewer account can-i get applications 'dso202/tasktracker-dev'
argocd --argocd-context reviewer account can-i sync applications 'dso202/tasktracker-dev'
argocd --argocd-context reviewer account can-i get logs 'dso202/tasktracker-dev'
argocd --argocd-context reviewer proj get platform 2>&1 | grep -o 'PermissionDenied desc = [^"]*'
```

```text
'reviewer:login' logged in successfully
Context 'reviewer' updated
NAME                        PROJECT  STATUS  HEALTH   SYNCPOLICY  TARGET
argocd/tasktracker-dev      dso202   Synced  Healthy  Auto-Prune  main
argocd/tasktracker-staging  dso202   Synced  Healthy  Manual      v1.0.0
yes
no
no
PermissionDenied desc = permission denied: projects, get, platform, sub: reviewer, iat: 2026-12-04T12:50:13Z
```

![Reviewer permission tests](screenshots/task06-02-reviewer-permission-tests.png)

*The reviewer sees only `tasktracker-dev` and `tasktracker-staging`; `get applications` is `yes`, `sync applications` is `no`, `get logs` is `no`, and reading the `platform` project is denied.*

![Sync refused in the reviewer window](screenshots/task06-03-reviewer-ui-sync-refused.png)

*In the reviewer's browser window, pressing SYNC and then SYNCHRONIZE on `tasktracker-dev` is refused with "permission denied: applications, sync, dso202/tasktracker-dev, sub: reviewer". The "Author" row was hidden in the browser before the capture to keep an email address out of the report.*

Before step 4, a request to the log API for the backend Deployment returned HTTP 403 for the reviewer (`permission denied: logs, get, dso202/tasktracker-dev, sub: reviewer`) and HTTP 200 for admin.

#### Log access granted (step 4)

The policy line was committed and pushed, then the hand applied bootstrap layer was applied again, because `argocd-rbac-cm` is not managed by the root Application:

```bash
kubectl apply -k bootstrap/argocd --server-side --force-conflicts 2>&1 | grep -E 'argocd-rbac-cm|Warning|error'
kubectl get configmap argocd-rbac-cm -n argocd -o yaml | grep 'p, reviewer'
argocd --argocd-context reviewer account can-i get logs 'dso202/tasktracker-dev'
```

```text
configmap/argocd-rbac-cm serverside-applied
    p, reviewer, applications, get, dso202/*, allow
    p, reviewer, projects, get, dso202, allow
    p, reviewer, logs, get, dso202/*, allow
yes
```

![Logs policy applied](screenshots/task06-04-logs-policy-applied.png)

*The live ConfigMap now holds the logs rule and the answer is `yes` straight away; no restart of the API server was needed.*

The answer was `yes`, but the UI still showed no Pod to open: the `dso202` project whitelist did not include `Pod` or `ReplicaSet`, and Argo CD leaves kinds the project does not permit out of the resource tree. After those two kinds were added to [argocd/projects/dso202.yaml](../argocd/projects/dso202.yaml) and pushed, the root applied the change and the tree of `tasktracker-dev` listed its ReplicaSets and Pods.

![Pod logs in the reviewer window](screenshots/task06-05-reviewer-ui-pod-logs.png)

*The reviewer's browser window shows the LOGS tab of the backend Pod, with `[db] connected` and `[server] listening on :8080`.*

![Reviewer user info](screenshots/task06-06-reviewer-ui-user-info.png)

*The User Info page of the same window confirms that the session belongs to `reviewer`.*

#### CLI back to admin (step 5)

```bash
unset REVIEWER_PW
ADMIN_PW="$(argocd admin initial-password -n argocd | head -1)"
argocd login localhost:8080 --username admin --insecure --password "$ADMIN_PW"
unset ADMIN_PW
argocd context
argocd account get-user-info
```

```text
'admin:login' logged in successfully
Context 'localhost:8080' updated
CURRENT  NAME            SERVER
*        localhost:8080  localhost:8080
         reviewer        localhost:8080
Logged In: true
Username: admin
Issuer: argocd
Groups:
```

![CLI back to admin](screenshots/task06-07-cli-back-to-admin.png)

*The current context is `localhost:8080` again, signed in as `admin`, while the `reviewer` context is kept separately.*

### Observation

With `policy.default` empty, the reviewer can do only what `policy.csv` names, and every refusal (sync, logs, the `platform` project) came from Argo CD, not from Kubernetes. The logs rule took effect only after the bootstrap layer was applied again by hand, which shows that this ConfigMap is outside the root's control (Q6). The task also showed that a project whitelist limits what Argo CD shows, not only what it deploys: until `Pod` and `ReplicaSet` were allowed, neither admin nor reviewer could see the Pods of `tasktracker-dev` in Argo CD. The CLI `argocd login` without `--name` would have replaced the admin context, so the reviewer was always used through `--argocd-context reviewer` (answer Q4 in the README).

## Problems Faced

1. The Assignment 2 ResourceQuota allows only 4 Pods in a namespace. With the database, backend and frontend running, a faulty backend rollout in Task 7 holds four Pods at once (the old and the new backend Pod), and Task 8, Drill 1 scales the backend up by hand, so the original limit left no room. The `pods` value was raised from `"4"` to `"6"` in [platform/dev/quota-and-limits.yaml](../platform/dev/quota-and-limits.yaml) and [platform/staging/quota-and-limits.yaml](../platform/staging/quota-and-limits.yaml), with the reason in each file's header. The CPU and memory values were kept from Assignment 2: a rolling update with the smoke test needs at most 1.75 CPU and about 1.16 GiB of limits, which fits within `limits.cpu: "2"` and `limits.memory: 2Gi`. A third backend replica would need 2.2 CPU of limits, so in Task 8, Drill 1 the quota is still expected to reject it on CPU; `limits.cpu` was deliberately left at the Assignment 2 value.
2. During the Argo CD installation, `argocd-server` stayed in `CreateContainerConfigError` for about 16 minutes with the message `secret "argocd-redis" not found`. The Secret is created by the `secret-init` init container of the Redis Pod (`argocd admin redis-initial-password`). On the slow network all Pods waited about seven minutes for the 211 MB `quay.io/argoproj/argocd:v3.5.6` image, and `argocd-server` received it two seconds before the Redis init container ran, so the Secret did not exist yet. The kubelet pulls one image at a time per node and the upstream manifest uses `imagePullPolicy: Always`, so the retry waited behind the Redis and Dex image pulls on the same node. Once those finished, the container was created and started without any change. Nothing in `bootstrap/argocd` was involved: the two patches touch only `argocd-cm` and `argocd-rbac-cm`.
3. The Dex Pod restarted once with `server.secretkey is missing`. The key is written into `argocd-secret` by `argocd-server` on its first start, and Dex started before that happened. After the restart the key existed and Dex stayed Running.
4. After `kubectl apply -f bootstrap/root`, the root Application stayed at `Unknown` with `ComparisonError: ... context deadline exceeded`. The repo server logs showed `git checkout ... fatal: unable to read tree` (the first clone had been cut off) followed by `git fetch ... failed timeout after 1m30s` on every retry. GitHub was serving data at about 28 KB/s, the repository is about 4 MB, and the repo server stops any git command after 90 seconds by default; a stopped fetch starts again from zero, so it could never finish. A hard refresh gave the same result. The fix was declarative: a small patch, [bootstrap/argocd/repo-server-exec-timeout-patch.yaml](../bootstrap/argocd/repo-server-exec-timeout-patch.yaml), sets `ARGOCD_EXEC_TIMEOUT` to `10m` on `argocd-repo-server`. It is referenced from the kustomization next to the two ConfigMap patches, committed, and applied by re-running the Task 2 bootstrap with server side apply. The upstream manifest itself was not changed, and the README lists the setting so a rebuild uses it too. New screenshots were also saved at half size as compressed PNG files to keep the repository small.
5. The dev frontend at `http://localhost:30080` loads but shows "BACKEND UNREACHABLE". The frontend calls `BACKEND_URL` from the browser, and in the cluster that value is the internal name `http://tasktracker-backend:8080`, which the host cannot resolve. The frontend image has no proxy for `/api`. Assignment 1 had the same limit. The CRUD cycle was therefore run with `curl` through a port forwarded backend on host port 8082, as in Assignment 1, and nothing in the cluster or in Git was changed for it.
6. The brief expects the root Application to stay not `Healthy` until staging has been synced once. On Argo CD v3.5.6 the root showed the staging child as `Missing` while reporting itself `Healthy`. The behaviour was recorded as observed (before and after screenshots in Task 5) and nothing was changed to force the expected state.
7. During the first staging sync, the screenshot helper passed its wait time to the shell as an extra command, which left a `zsh: command not found` line in the capture. A first sync cannot be repeated, so the image was replaced by `argocd app get tasktracker-staging --show-operation`, which shows the recorded result of that same sync (start and finish time, revision, phase and message).
8. After the logs rule was enabled in Task 6, `can-i get logs` answered `yes`, but the reviewer still could not see any Pod logs in the UI, and even admin received empty logs for `dso202` Pods through Argo CD. The resource tree of `tasktracker-dev` contained only the six whitelisted kinds, while `sealed-secrets` in the `platform` project showed its ReplicaSets and Pods. Argo CD v3.5.6 leaves child resources whose kind the project does not permit out of the tree, so there was no Pod to open. `ReplicaSet` and `Pod` were added to the `dso202` whitelist with a comment explaining why. This departs from the brief's rule that the whitelist names exactly the kinds the chart renders; both kinds are created by controllers inside the project's own namespaces and are still bounded by the quota, and none of the platform kinds was added.
9. The screenshot helper for the admin browser window picked the first browser page it found, which once was the reviewer window, and replaced the reviewer's session cookie with the admin one. This was noticed when the page reported `admin` as the user. The helper was changed to skip the reviewer window, the reviewer was signed in again, and only captures that show `sub: reviewer` or `Username: reviewer` are used as reviewer evidence.
