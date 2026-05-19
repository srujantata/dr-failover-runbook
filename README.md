# dr-failover-runbook

![AWS](https://img.shields.io/badge/AWS-Multi--Region-FF9900?logo=amazon-aws)
![RTO](https://img.shields.io/badge/RTO-30%20min-brightgreen)
![RPO](https://img.shields.io/badge/RPO-5%20min-brightgreen)
![Velero](https://img.shields.io/badge/Backup-Velero-00ADEF)
![Aurora](https://img.shields.io/badge/DB-Aurora%20Global-FF9900?logo=amazon-aws)
![License](https://img.shields.io/badge/license-MIT-blue)

> Active-passive disaster recovery for the DevOps platform.
> **Primary:** `us-east-1` (active, all traffic)
> **Standby:** `us-west-2` (passive, warm — scaled down but ready)
> **RTO:** 30 minutes | **RPO:** 5 minutes

---

## DR Architecture

```
                        ┌─────────────────────────┐
                        │   Route53 Health Check   │
                        │  primary.devops.internal │
                        └────────┬────────────────┘
                    Healthy ─────┘       └───── Unhealthy (failover fires)
                        │                          │
          ┌─────────────▼──────────┐   ┌───────────▼──────────────┐
          │   us-east-1 (Primary)  │   │   us-west-2 (Standby)    │
          │   ● EKS cluster ACTIVE │   │   ● EKS cluster SCALED   │
          │   ● Aurora write       │   │   ● Aurora read replica  │
          │   ● S3 source          │   │   ● S3 replica (CRR)     │
          │   ● EFS active         │   │   ● EFS replica          │
          └────────────────────────┘   └──────────────────────────┘
                        │                          ▲
                        └── replication ───────────┘
                              (continuous)
```

---

## Data Protection Per Component

| Component | DR Mechanism | Replication Lag | RPO |
|-----------|-------------|-----------------|-----|
| **Aurora PostgreSQL** | Global Database — promoted to write on failover | ~1 second | ~1s |
| **S3** (Artifactory / Harbor) | Cross-Region Replication (CRR) — async | Near real-time | <1 min |
| **EFS** (Jenkins workspace / Bitbucket repos) | EFS Replication — managed by AWS | <5 minutes | 5 min |
| **EKS cluster state** | Velero snapshots to S3 — daily + pre-change | Snapshot-based | 24h (or last snapshot) |
| **Helm values / config** | Git (this repo) — already replicated | Real-time | 0 |
| **DNS** | Route53 health check failover | ~90 seconds | N/A |
| **Secrets** | AWS Secrets Manager — regional, replicated | ~1 minute | <1 min |

---

## Failover Runbook — Step by Step

> **Trigger:** Primary region (us-east-1) is unreachable, health check failing >3 consecutive times.
> **Executor:** On-call engineer or [infra-prompt-engine](https://github.com/srujantata/infra-prompt-engine) (planned: `"activate DR failover"` prompt)

### Phase 1 — Confirm outage (0–5 min)

```bash
# Confirm primary is down
curl -sf https://primary.devops.internal/health || echo "PRIMARY DOWN"

# Check Route53 health check status
aws route53 get-health-check-status \
  --health-check-id <PRIMARY_HEALTH_CHECK_ID> \
  --region us-east-1

# Confirm standby is reachable
aws eks describe-cluster --name devops-poc-dr --region us-west-2 \
  --query 'cluster.status'
```

### Phase 2 — Promote Aurora (5–10 min)

```bash
# Promote the us-west-2 read replica to standalone writer
aws rds promote-read-replica-db-cluster \
  --db-cluster-identifier devops-poc-dr \
  --region us-west-2

# Wait for promotion to complete (~3 min)
aws rds wait db-cluster-available \
  --db-cluster-identifier devops-poc-dr \
  --region us-west-2

echo "Aurora write endpoint now in us-west-2"
```

### Phase 3 — Scale up standby EKS (10–20 min)

```bash
# Configure kubectl for standby cluster
aws eks update-kubeconfig --name devops-poc-dr --region us-west-2

# Scale node group from 0 to active count
aws eks update-nodegroup-config \
  --cluster-name devops-poc-dr \
  --nodegroup-name poc-nodes-dr \
  --scaling-config minSize=2,maxSize=3,desiredSize=2 \
  --region us-west-2

# Wait for nodes
kubectl wait --for=condition=Ready nodes --all --timeout=600s

# Restore workloads from Velero snapshot
velero restore create dr-restore-$(date +%Y%m%d) \
  --from-backup devops-platform-daily-latest \
  --wait
```

### Phase 4 — Update DNS (20–25 min)

```bash
# Flip Route53 to point to us-west-2 load balancers
aws route53 change-resource-record-sets \
  --hosted-zone-id <HOSTED_ZONE_ID> \
  --change-batch file://dns-failover-us-west-2.json

# Verify DNS propagation
dig +short primary.devops.internal
# Should return us-west-2 LB IP
```

### Phase 5 — Verify (25–30 min)

```bash
# Check all pods running in us-west-2
kubectl get pods -A

# Spot-check each tool
curl -sf http://JENKINS_DR_URL:8080/login  && echo "Jenkins OK"
curl -sf http://SONARQUBE_DR_URL:9000/api/system/health | python -m json.tool
curl -sf http://HARBOR_DR_URL/api/v2.0/systeminfo && echo "Harbor OK"

echo "Failover complete. RTO achieved."
```

---

## Failback Runbook (Return to us-east-1)

Once us-east-1 is restored:

```bash
# 1. Sync data back (S3, EFS) — let CRR drain
# 2. Restore Aurora to us-east-1 (re-establish Global DB)
aws rds create-global-cluster \
  --global-cluster-identifier devops-platform-global \
  --source-db-cluster-identifier devops-poc-dr

# 3. Scale up us-east-1 EKS nodes
aws eks update-nodegroup-config \
  --cluster-name devops-poc \
  --nodegroup-name poc-nodes \
  --scaling-config minSize=2,maxSize=3,desiredSize=2 \
  --region us-east-1

# 4. Flip DNS back to us-east-1
aws route53 change-resource-record-sets \
  --hosted-zone-id <HOSTED_ZONE_ID> \
  --change-batch file://dns-failback-us-east-1.json

# 5. Scale down us-west-2 standby
aws eks update-nodegroup-config \
  --cluster-name devops-poc-dr \
  --nodegroup-name poc-nodes-dr \
  --scaling-config minSize=0,maxSize=3,desiredSize=0 \
  --region us-west-2
```

---

## Velero Backup Configuration

```bash
# Install Velero with AWS S3 backend
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.8.0 \
  --bucket devops-velero-backups-296214942633 \
  --backup-location-config region=us-east-1 \
  --snapshot-location-config region=us-east-1 \
  --secret-file ./velero-credentials

# Daily backup schedule (all namespaces)
velero schedule create devops-platform-daily \
  --schedule="0 2 * * *" \
  --ttl 168h0m0s \
  --include-namespaces jenkins,sonarqube,harbor,argocd

# Manual backup before risky changes
velero backup create pre-change-$(date +%Y%m%d-%H%M) \
  --include-namespaces jenkins,sonarqube,harbor,argocd

# List backups
velero backup get

# Restore from latest
velero restore create --from-backup devops-platform-daily-YYYYMMDD
```

---

## Cost — DR Infrastructure

| Resource | us-east-1 (primary) | us-west-2 (standby) |
|----------|--------------------|--------------------|
| EKS Control Plane | $72/mo | $72/mo |
| EC2 Nodes (active) | $50/mo (2× t3.medium) | $0 (scaled to 0) |
| Aurora Global DB | $150/mo | Included (read replica) |
| S3 + CRR | $5/mo | $2/mo replication |
| EFS + replication | $20/mo | $5/mo |
| Route53 health check | $1/mo | — |
| Velero S3 bucket | $2/mo | — |
| **Total** | **~$300/mo** | **~$80/mo** |
| **Combined DR cost** | **~$380/mo** | |

> POC does not deploy DR infrastructure — estimated cost only. Apply with `terraform apply` in `aws-eks-platform/terraform/environments/production` when ready.

---

## DR Test Plan (Quarterly)

| Test | Frequency | Expected Result | Pass Criteria |
|------|-----------|----------------|---------------|
| Velero restore test | Monthly | All namespaces restored cleanly | 0 failed restores |
| Aurora failover drill | Quarterly | Promotion completes in <5 min | Write endpoint active in us-west-2 |
| Full failover simulation | Quarterly | All tools accessible in us-west-2 | RTO <30 min end-to-end |
| DNS failover test | Monthly | Route53 flips in <2 min | Tool URLs resolve to us-west-2 LBs |
| Failback test | Quarterly | Return to us-east-1 clean | No data loss, no duplicate writes |

---

## Repository Structure

```
dr-failover-runbook/
│
├── runbooks/
│   ├── failover-to-us-west-2.md    ← This document in executable form
│   ├── failback-to-us-east-1.md
│   └── velero-restore.md
│
├── terraform/
│   └── dr-standby/
│       └── main.tf                  ← us-west-2 standby cluster (warm)
│
├── dns/
│   ├── dns-failover-us-west-2.json  ← Route53 change batch for failover
│   └── dns-failback-us-east-1.json  ← Route53 change batch for failback
│
└── README.md
```

---

## Future: Prompt-Driven Failover

Planned in [infra-prompt-engine v3.0 ROADMAP](https://github.com/srujantata/infra-prompt-engine/blob/master/ROADMAP.md):

```
You: "activate DR failover"
        ↓
AI confirms: "Primary health check has failed 5 times. Initiating failover to us-west-2.
             Estimated completion: 28 minutes. Proceed?"
        ↓
You: "yes"
        ↓
AI executes all 5 phases above automatically
Posts step-by-step progress to Slack
Confirms: "Failover complete. All tools live in us-west-2. RTO: 24 minutes."
```

---

## Related Repos

| Repo | Purpose |
|------|---------|
| [aws-eks-platform](https://github.com/srujantata/aws-eks-platform) | Primary EKS cluster + Terraform |
| [infra-prompt-engine](https://github.com/srujantata/infra-prompt-engine) | AI admin layer — planned failover prompt |
| [devops-toolchain-helm](https://github.com/srujantata/devops-toolchain-helm) | Tool Helm values — restored by Velero |
| [github-actions-iac](https://github.com/srujantata/github-actions-iac) | GitHub Actions OIDC workflows |

---

## Skills Demonstrated

`Disaster Recovery` · `Aurora Global Database` · `S3 Cross-Region Replication` · `EFS Replication` · `Velero` · `Route53 Failover` · `AWS Multi-Region` · `RTO/RPO design` · `SRE` · `Runbook authoring` · `Chaos engineering prep`
