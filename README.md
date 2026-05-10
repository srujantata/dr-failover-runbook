# dr-failover-runbook

![AWS](https://img.shields.io/badge/AWS-DR-FF9900?logo=amazon-aws)
![RTO](https://img.shields.io/badge/RTO-30min-green)
![RPO](https://img.shields.io/badge/RPO-5min-green)

Active-passive disaster recovery for the DevOps platform. Primary: `us-east-1`. Standby: `us-west-2`.

## DR Strategy

| Component | Mechanism | RPO |
|-----------|-----------|-----|
| Aurora PostgreSQL | Global Database read replica | ~1s |
| S3 (Artifactory/Harbor) | Cross-Region Replication | Near real-time |
| EFS (Jenkins/Bitbucket) | EFS Replication | ~5 min |
| EKS cluster state | Velero daily snapshots | 24h |
| DNS | Route53 health check failover | ~90s |

## Skills Demonstrated

`Disaster Recovery` · `Aurora Global DB` · `Velero` · `Route53` · `SRE` · `RTO/RPO`

---

> POC config — destroy when done, see [aws-eks-platform/COST.md](../aws-eks-platform/COST.md)
