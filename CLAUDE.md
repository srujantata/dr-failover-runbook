# dr-failover-runbook — LLM Context

## What This Repo Does
Disaster recovery infrastructure and runbooks for the DevOps platform. Active-passive DR: primary `us-east-1`, standby `us-west-2`.

**Current status: PRODUCTION PHASE ONLY** — POC does not deploy DR. This repo documents the production DR design and contains the Terraform + runbooks for when production is activated.

## DR Architecture
```
PRIMARY (us-east-1) — ACTIVE         STANDBY (us-west-2) — PASSIVE
────────────────────                 ────────────────────────────────
EKS (full scale)        ──replication──▶  EKS (tools scaled to 1 replica)
Aurora Writer           ──global db──▶    Aurora Read Replica
S3 Artifactory bucket   ──S3 CRR──▶       S3 replica bucket
S3 Harbor bucket        ──S3 CRR──▶       S3 replica bucket
EFS (Jenkins/Bitbucket) ──EFS replication──▶ EFS replica
Velero daily snapshots  ──S3 CRR──▶       Backup bucket
Route53 health check    ── fails ──▶      Route53 failover → DR ALB
```

## SLA Targets
| Metric | Target | Mechanism |
|--------|--------|-----------|
| RTO (Recovery Time Objective) | 30 minutes | Route53 auto-DNS + manual scale-up |
| RPO (Recovery Point Objective) | 5 minutes | EFS replication lag |
| DNS cutover | ~90 seconds | Route53 health check (3 × 30s interval) |
| Aurora promotion | ~5 minutes | `aws rds failover-global-cluster` |

## Directory Structure
```
terraform/
├── dr-region/           ← EKS + VPC in us-west-2 (passive)
│   ├── main.tf
│   ├── variables.tf
│   └── backend.tf
└── global-db/           ← Aurora Global Cluster spanning both regions

runbooks/
├── failover.md          ← Step-by-step manual failover procedure
├── failback.md          ← Returning to primary after incident
└── test-dr.md           ← Quarterly DR test procedure (non-destructive)

velero/
└── schedule.yaml        ← Daily backup schedule, 30-day TTL
```

## Failover Runbook (summary — full detail in runbooks/failover.md)
```bash
# 1. Promote Aurora DR to writer (~5 min)
aws rds failover-global-cluster \
  --global-cluster-identifier devops-global \
  --target-db-cluster-identifier arn:aws:rds:us-west-2:ACCOUNT:cluster:devops-dr

# 2. Scale up tools in DR EKS
kubectl --context dr-cluster scale statefulset jenkins --replicas=2 -n jenkins
kubectl --context dr-cluster scale statefulset artifactory --replicas=3 -n artifactory
kubectl --context dr-cluster scale statefulset bitbucket --replicas=3 -n bitbucket

# 3. Update DB connection strings if needed
kubectl --context dr-cluster set env statefulset/jenkins DB_HOST=<new-writer-endpoint> -n jenkins

# 4. Verify all tools healthy
kubectl --context dr-cluster get pods -A | grep -v Running
```

## What NOT to Do
- Never promote the DR Aurora cluster without confirming primary is truly down — split-brain risk
- Never skip the DR test procedure — untested failover fails when you need it most
- Never scale up DR tools while primary is still serving traffic (double-write risk for Bitbucket)
- Don't set Route53 TTL above 60s for DR records — higher TTL = slower DNS failover

## Related Repos
- `aws-eks-platform` — primary region infra; DR mirrors its Terraform modules
- `devops-toolchain-helm` — ArgoCD ApplicationSet in DR cluster pulls from same chart values
