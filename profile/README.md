# kindstack

Cloud provider APIs, emulated inside a local Kubernetes cluster.

Every stand-in runs in the cluster as a Kubernetes workload, so it starts with the cluster, keeps its data on volumes and goes away with it.

| Project | Import path | What it is |
|---|---|---|
| [kind-aws](https://github.com/kindstack-io/kind-aws) | `kindstack.io/kind-aws` | A kind cluster shaped like EKS, with local stand-ins for RDS, ElastiCache, MSK, S3, Pod Identity, ECR and load balancers |
| [localiam](https://github.com/kindstack-io/localiam) | `kindstack.io/localiam` | Local AWS IAM data-plane auth for Redis, Postgres and Kafka |

Docs and import paths: [kindstack.io](https://kindstack.io)
