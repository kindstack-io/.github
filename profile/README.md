# kindstack

Cloud provider APIs, emulated inside a local Kubernetes cluster.

Every stand-in runs in the cluster as a Kubernetes workload, so it starts with the cluster, keeps its data on volumes and goes away with it.

| Project | Import path | What it is |
|---|---|---|
| [kind-aws](https://github.com/kindstack-io/kind-aws) | `kindstack.io/kind-aws` | A kind cluster shaped like EKS, with local stand-ins for RDS, ElastiCache, MSK, S3, Pod Identity, ECR and load balancers |
| [localiam](https://github.com/kindstack-io/localiam) | `kindstack.io/localiam` | Local AWS IAM data-plane auth for Redis, Postgres and Kafka |

## Naming

- **Providers are `kind-<cloud>`**: a kind cluster shaped like that cloud's managed Kubernetes (`kind-aws`; later `kind-gcp`, `kind-azure`).
- **Shared components get a plain, descriptive name with no prefix** (`localiam`). They run as containers, are not tied to kind, and any provider can use them.
- **Import paths are `kindstack.io/<repo>`** and images are published under the org.

kindstack is an independent project. It is not affiliated with the Kubernetes [kind](https://kind.sigs.k8s.io) project or with LocalStack.

Docs and import paths: [kindstack.io](https://kindstack.io)
