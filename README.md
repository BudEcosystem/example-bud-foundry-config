# Bud Foundry configuration template

This repository is the customer-neutral base used by `budctl install` when it
initializes an empty GitOps repository.

Do not apply this repository directly. The shared values contain development
placeholders where the charts require a value, and they are deliberately
incomplete without an environment overlay. `budctl` generates that overlay,
creates coordinated credentials, encrypts every secret file with SOPS, and
commits the result to the operator's target repository.

## Layout

```text
apps/
└── example.yaml       # illustrative bootstrap Application
appsets/
└── example.yaml       # illustrative rendered ApplicationSet
values/
├── argocd/                    # common ArgoCD scheduling values
├── bud/                       # illustrative generated public Bud overlay
├── cert-manager/              # cert-manager operator and self-signed ingress shim
├── cert-manager-resources/    # issuers, the self-signed CA and its bundles
├── clickhouse/                # Bud databases (clickhouse-resources)
├── clickhouse-operator/       # Altinity operator scheduling
├── cnpg-system/               # CloudNativePG operator scheduling, OpenShift
├── dapr/                      # Dapr control-plane profile
├── kafka/                     # Bud user (strimzi-resources)
├── keycloak/                  # realm/client baseline and Bud theme
├── kyverno/                   # Kyverno scheduling and OpenShift users
├── kyverno-resources/         # the private-CA injection ClusterPolicy
├── mongodb/                   # Bud/Novu database baseline (psmdb-resources)
├── opensandbox/               # OpenSandbox profile, minimal sizing, OpenShift
├── postgres/                  # Bud service databases and poolers (cnpg-resources)
├── psmdb-operator/            # Percona operator scheduling
├── seaweedfs/                 # Bud buckets and S3 policy (seaweedfs-resources)
├── seaweedfs-operator/        # SeaweedFS operator, webhook certificate
├── strimzi-cluster-operator/  # Strimzi operator scheduling
├── trust-manager/             # trust-manager scheduling
└── valkey/                    # replication, persistence, keyspace notifications, OpenShift
```

The `example` files are documentation, not installation input. They use a
non-functional repository URL and include every generated public overlay, with
empty placeholders in place of the secret files. During an installation, budctl generates:

- `apps/<environment>.yaml` and `appsets/<environment>.yaml`;
- `values/<component>/values.<environment>.yaml`;
- SOPS-encrypted `values/<component>/secrets.<environment>.yaml`;
- an environment-specific rule in `.sops.yaml`.

Each data store, cert-manager, Kyverno and OpenSandbox is installed as its
upstream operator chart plus a Bud `*-resources` chart from
`registry.bud.studio/charts`. The Keycloak operator comes from the upstream
`keycloak-k8s-resources` kustomization and OpenSandbox from its Git release
tag, since it publishes no Helm repository. The resources Application keeps the component's name and Helm
release.

OpenSandbox is included by default. Self-signed and imported internal-CA
installations automatically include Kyverno for CA trust injection. Public
ACME modes use cert-manager without Kyverno; externally terminated TLS omits
both. Bud Studio is the only optional add-on.

The generated ArgoCD secret values configure authenticated access to the Bud
OCI chart repository. Private Git access and internal issuing-CA key material
are also generated only as SOPS-encrypted values; this template contains no
credentials.

## Use through budctl

Run the guided installer:

```bash
curl -fsSL https://get.budecosystem.com/install.sh | sh
```

For a non-interactive preview:

```bash
budctl install --plan --no-prompt \
  --repo https://github.com/acme/bud-config.git \
  --environment production \
  --domain bud.example.com \
  --ingress-class nginx \
  --storage-class standard \
  --tls self-signed \
  --registry-user robot \
  --registry-password "$BUD_REGISTRY_PASSWORD" \
  --admin-email admin@example.com
```

Extra environment variables for a Bud service go in the same overlay:
`budctl install --env budapp.LOG_LEVEL=debug` writes
`microservices.budapp.env.LOG_LEVEL` to `values/bud/values.<environment>.yaml`,
as in `values/bud/values.example.yaml`. `global` instead of a service name sets
the variable for every service, and `--env-secret` writes it to the
SOPS-encrypted `secrets.<environment>.yaml`.

The installer copies only its explicit allow-list of shared files into the
target repository. Adding a customer overlay—or the illustrative `example`
files—does not make budctl distribute it.

