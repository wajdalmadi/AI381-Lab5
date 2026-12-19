# AKS Monthly Cost Estimate

This is an illustrative monthly cost estimate for deploying the Churn API on Azure Kubernetes Service (AKS).

## Assumptions
- AKS cluster with 2 worker nodes.
- Each node: 2 vCPU and 4 GB RAM.
- Deployment: 2 replicas, scalable up to 5 replicas.
- CPU request: 100m, limit: 500m per pod.
- Memory request: 128Mi, limit: 512Mi per pod.
- Estimated runtime: 730 hours/month.
- Region and actual Azure prices may change the final cost.

## Estimated Monthly Costs (USD)

| Component | Estimated Monthly Cost |
|---|---:|
| 2 worker nodes | $120 |
| AKS cluster management | $73 |
| Managed disk storage | $10 |
| Load balancing and networking | $20 |
| Monitoring and logging | $15 |
| **Estimated Total** | **$238/month** |

## Notes
These values are planning assumptions, not a live Azure quotation.
Actual costs depend on the Azure region, VM SKU, uptime, storage,
network traffic, monitoring ingestion, and applicable AKS pricing tier.

For production deployment, Azure Cost Management should be used
to monitor actual consumption and optimize resources.
