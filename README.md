# DevOps | MLOps | AI Infrastructure

DevOps engineer building secure, automated cloud platforms for software, machine learning and AI workloads, and putting AI into production safely.

## Featured projects

### [Online Boutique on AWS EKS, with an AI SRE agent](https://github.com/kolade86/online-boutique-aws-eks)

A 12-service platform on EKS, built in stages from Terraform to GitOps, with an AI agent that investigates alerts and proposes fixes as pull requests.

- **7 real incidents, 6 fixed** by the agent's pull requests; **0 wrong changes** allowed across 51 judged runs
- **About 5¢ and 13 seconds** per investigation, tracked on its own Grafana dashboard
- Diagnosed a fault **no alert could catch** in 35 seconds
- Read-only access, a one-file allow-list, an evidence gate, and human approval for every change
- Terraform, Argo CD, GitHub Actions with OIDC, Prometheus, External Secrets

### [NYC Taxi demand forecasting on SageMaker](https://github.com/kolade86/nyc-taxi-mlops-sagemaker)

An end-to-end, AWS-native MLOps pipeline, fully in Terraform.

- Glue ETL → SageMaker Pipelines → quality gate → Model Registry → approval-triggered deployment
- Model Monitor detects drift and alerts by email
- [Headline result, e.g. "X% lower error than the same-hour-last-week baseline"]
- [What's automated, e.g. "Retrains and redeploys from new data with one approval"]

## At work

Infrastructure for a healthcare data platform that turns billing files into payment forecasts:

- Event-driven ETL on AWS: SFTP into S3, Lambda processing with ML scoring, RDS PostgreSQL
- Automated data-quality checks and alerting that caught record drops headline metrics missed
- End-to-end lineage across 41,000+ files; separation of live and historical data
- Multi-account Terraform, self-hosted Vault with dynamic credentials, CI that promotes the same image digest from dev to prod

## Technical expertise

| Domain | Technologies |
|---|---|
| Cloud | AWS, GCP |
| Infrastructure as code | Terraform |
| Containers | Kubernetes (EKS), Docker, Helm, Kustomize, ECS Fargate |
| Serverless and event-driven | Lambda, EventBridge, SQS, S3 events, AWS Transfer Family, Serverless Framework |
| CI/CD and GitOps | GitHub Actions (incl. self-hosted runners), GitLab CI/CD, Argo CD |
| Observability | Prometheus, Grafana, Alertmanager, CloudWatch, Datadog |
| Security | HashiCorp Vault, IAM, RBAC, OIDC, AWS Secrets Manager |
| Data | RDS PostgreSQL, ETL pipelines, data validation |
| MLOps and AI | SageMaker, MLflow, AI agents, LLM integration, model serving |
| Programming | Python, Bash, FastAPI |

---

**Open to MLOps, ML platform and AI infrastructure roles** · [LinkedIn](https://www.linkedin.com/in/ola-odusanya-0653b3291)
