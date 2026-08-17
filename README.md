# crossplane-gcp-db-firestore

This Crossplane project provisions a Google Cloud Firestore database using the Upbound GCP Firestore provider (`provider-gcp-firestore`).

## Architecture

### Flowchart
```mermaid
graph TD
    A[User] -->|kubectl apply claim| B(Crossplane)
    B -->|Reconcile Composite| C[GCP Firestore Provider]
    C -->|Auth via ProviderConfig| D{GCP API}
    D -->|Create| E[Firestore Database]
    E -->|Readiness| C
    C -->|status| B
    B -->|database name, ID, location| A
```

### Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant X as Crossplane
    participant P as GCP Firestore Provider
    participant API as GCP Cloud API

    U->>X: kubectl apply -f claim.yaml
    X->>P: Create Composite (XRD + Composition)
    P->>API: Authenticate using ProviderConfig secret
    P->>API: Create Firestore Database
    API-->>P: Database Provisioned
    P-->>X: Resources Ready (status.atProvider)
    X-->>U: Outputs (Database Name, ID, Location)
```

## Firestore Specifications
- **Database Mode**: `FIRESTORE_NATIVE` or `DATASTORE_MODE`.
- **Location**: Restricted to `us-west1`, `us-central1`, or `us-east1` (GCP Always Free Tier regions).
- **Type**: Defaults to `FIRESTORE_NATIVE`.
- **Provisioning Only**: This project creates the Firestore database resource only; no collections or documents are created.
- **Deletion Protection**: Disabled so the database can be removed by deleting the claim.

## GCP Free Tier Limits (Always Free)
To stay within the free tier, ensure your usage does not exceed:
- **Document Reads**: 50,000 per day.
- **Document Writes**: 20,000 per day.
- **Document Deletes**: 20,000 per day.
- **Storage**: 1 GiB of stored data.
- **Network Egress**: 10 GiB per month (within the same region).

## Prerequisites
1.  **A Kubernetes cluster** with **Crossplane** installed.
    ```bash
    # Add the Crossplane Helm repository
    helm repo add crossplane-stable https://charts.crossplane.io/stable
    helm repo update

    # Install Crossplane
    helm install crossplane crossplane-stable/crossplane --namespace crossplane-system --create-namespace
    ```
2.  **kubectl** [configured](https://kubernetes.io/docs/tasks/tools/) to talk to your cluster.
3.  **Google Cloud SDK**: [Installed and initialized](https://cloud.google.com/sdk/docs/install).
4.  **Enable the Firestore API** in your GCP project:
    ```bash
    gcloud services enable firestore.googleapis.com
    ```
5.  **Ensure the authenticating identity has the required IAM role**. The `roles/editor` role is **not sufficient**. One of the following roles is required:
    - `roles/datastore.owner` (Cloud Datastore Owner)
    - `roles/firestore.admin` (Firestore Admin)

    If your project requires conditions on IAM bindings, add the role with a condition:
    ```bash
    gcloud projects add-iam-policy-binding PROJECT_ID \
      --member="serviceAccount:YOUR_SA_EMAIL" \
      --role="roles/datastore.owner" \
      --condition="expression=request.time < timestamp('2027-01-01T00:00:00Z'),title=cp-firestore-access"
    ```

## Setup & Deployment

1.  **Authenticate Locally** (only needed to generate a service account key):
    ```bash
    gcloud auth application-default login
    gcloud config set project your-project-id
    ```

2.  **Create the GCP credentials secret** in the cluster:
    ```bash
    # Base64-encode your service account JSON key
    CREDS=$(base64 -w0 /path/to/service-account-key.json)

    # Create the secret consumed by the ProviderConfig
    kubectl create secret generic gcp-creds \
      --namespace crossplane-system \
      --from-literal=creds="$CREDS"
    ```
    > Alternatively, edit `provider/credentials-secret.yaml` with the base64-encoded key and run `kubectl apply -f provider/credentials-secret.yaml`.

3.  **Install the GCP Firestore Provider**:
    ```bash
    kubectl apply -f provider/provider.yaml

    # Wait until the provider is healthy
    kubectl wait --for=condition=Healthy provider/upbound-provider-gcp-firestore --timeout=300s
    ```

4.  **Configure the ProviderConfig**:
    Edit `provider/provider-config.yaml` and set your `projectID`, then apply:
    ```bash
    kubectl apply -f provider/provider-config.yaml
    ```

5.  **Deploy the Composition** (XRD + Composition):
    ```bash
    kubectl apply -f composition/xrd.yaml
    kubectl apply -f composition/composition.yaml
    ```

6.  **Create a claim** (this creates the database):
    ```yaml
    apiVersion: firestore.gcp.example.org/v1alpha1
    kind: FirestoreDatabaseClaim
    metadata:
      name: my-firestore
      namespace: default
    spec:
      projectId: your-project-id
      region: us-central1
      databaseId: my-firestore-database
      databaseType: FIRESTORE_NATIVE
    ```
    > Edit `composition/claim.yaml` first and replace the `PROJECT_ID`, `REGION`,
    > `CLAIM_NAME`, `CLAIM_NAMESPACE`, `DATABASE_ID` and `DATABASE_TYPE`
    > placeholders (or use the example above), then apply it:
    ```bash
    kubectl apply -f composition/claim.yaml
    ```

7.  **Outputs**:
    Wait for the claim to become `Ready` and read the outputs from the claim status:
    ```bash
    kubectl wait --for=condition=Ready \
      firestoredatabaseclaims.firestore.gcp.example.org/my-firestore \
      --namespace default --timeout=600s

    kubectl get firestoredatabaseclaims.firestore.gcp.example.org/my-firestore \
      --namespace default \
      -o jsonpath='Name: {.status.databaseName}{"\n"}ID: {.status.databaseId}{"\n"}Location: {.status.location}{"\n"}'
    ```

### Alternative: Direct Managed Resources

Prefer not to use Compositions? Apply the managed resource directly (no XRD/Composition needed). `examples/firestore-database.yaml` ships the `Database`:

```bash
kubectl apply -f examples/firestore-database.yaml   # edit it first (project + names)
```

## Usage as a Composition

Reference this project as a Crossplane Composition in your own cluster. Since this repo ships the XRD and Composition, any cluster where the GCP Firestore provider is installed can consume the claim directly:

```yaml
apiVersion: firestore.gcp.example.org/v1alpha1
kind: FirestoreDatabaseClaim
metadata:
  name: my-firestore
  namespace: my-app
spec:
  projectId: my-project-id
  region: us-central1
  databaseId: my-app-firestore
  databaseType: FIRESTORE_NATIVE
```

Then read the database details from the claim status, for example:

```bash
kubectl get firestoredatabaseclaims.firestore.gcp.example.org/my-firestore \
  --namespace my-app \
  -o jsonpath='{.status.databaseName}'
```

Or pass the database name to an application as an environment variable (e.g. using a tool like [external-secrets](https://external-secrets.io) or a Kubernetes controller that syncs claim statuses into ConfigMaps/Secrets).

## Parameters

| Parameter | Description | Type | Default |
|-----------|-------------|------|---------|
| `projectId` | GCP project ID | `string` | (required) |
| `region` | GCP region (free tier: us-west1, us-central1, us-east1) | `string` | `"us-central1"` |
| `databaseId` | Firestore database ID | `string` | `"default"` |
| `databaseType` | Firestore database type: FIRESTORE_NATIVE or DATASTORE_MODE | `string` | `"FIRESTORE_NATIVE"` |

## Outputs

| Output | Description |
|--------|-------------|
| `databaseName` | Name of the created Firestore database |
| `databaseId` | ID of the created Firestore database |
| `location` | Location of the created Firestore database |

## Resources Created

- `Provider` – `upbound/provider-gcp-firestore` Crossplane provider package
- `ProviderConfig` – `gcp-provider-config` (GCP credentials + project)
- `CompositeResourceDefinition` – `firestoredatabases.firestore.gcp.example.org`
- `Composition` – `firestoredatabases.firestore.gcp.example.org`
- `Database` – `firestore.gcp.upbound.io/v1beta1` managed resource

## CI/CD Setup (GitHub Actions)

### Prerequisites
1.  **Install Crossplane** on a cluster reachable from GitHub Actions.
2.  **Enable the Firestore API** in your GCP project:
    ```bash
    gcloud services enable firestore.googleapis.com
    ```
3.  **Create a GCP service account** with the required role and generate a JSON key:
    - GCP Console → IAM & Admin → Service Accounts → Create Service Account
    - Grant role: **Cloud Datastore Owner** (`roles/datastore.owner`) or **Firestore Admin** (`roles/firestore.admin`)
    - Keys → Add Key → Create New Key → JSON
    - Copy the entire JSON file contents

4.  **Add GitHub secrets**:

    | Secret Name | Value |
    |---|---|
    | `GCP_SA_KEY` | Full JSON key from step 3 |
    | `KUBECONFIG` | Base64-encoded kubeconfig of the Crossplane cluster (`kubectl config view --minify --raw \| base64 -w0`) |

5.  **Run the workflow**:
    - **Apply**: Go to Actions → **CD - GCP Firestore Database (Apply)** → fill in all inputs
    - **Destroy**: Go to Actions → **CD - GCP Firestore Database (Destroy)** → fill in the claim name/namespace

## Destroy

To delete the database:

```bash
# Delete the claim -> deletes the composite and the managed resource
kubectl delete firestoredatabaseclaims.firestore.gcp.example.org/my-firestore \
  --namespace default

# Optional: uninstall the provider and its credentials
kubectl delete -f provider/provider.yaml
kubectl delete -f provider/provider-config.yaml
kubectl delete secret gcp-creds --namespace crossplane-system
```