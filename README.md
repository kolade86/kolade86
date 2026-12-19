# Cloud Engineering & Architecture | DevOps | MLOps | AI Infrastructure

Cloud and DevOps engineer running production AWS infrastructure for a healthcare data platform: serverless ETL with ML scoring, multi-account Terraform, Vault and CI/CD. I design and build secure, automated platforms for software, machine learning and AI workloads, and put AI into production safely.

## Featured projects

### [Online Boutique on AWS EKS, with an AI SRE agent](https://github.com/kolade86/online-boutique-aws-eks)

A 12-service platform on EKS, built in stages from Terraform to GitOps, with an AI agent that investigates alerts and proposes fixes as pull requests.

- **7 real incidents, 6 fixed** by the agent's pull requests; **0 wrong changes** allowed across 51 judged runs
- **About 5¢ and 13 seconds** per investigation, tracked on its own Grafana dashboard
- Diagnosed a fault **no alert could catch** in 35 seconds
- Read-only access, a one-file allow-list, an evidence gate, and human approval for every change
- Terraform, Argo CD, GitHub Actions with OIDC, Prometheus, External Secrets

### [NYC Taxi demand forecasting on SageMaker](https://github.com/kolade86/nyc-taxi-mlops-sagemaker)

An end-to-end, AWS-native MLOps system that retrains, gates, deploys and monitors itself, with one human approval. Fully in Terraform.

- **9.5% better** than a same-hour-last-week baseline (MAE 4.65 vs 5.14), **identical across 5 runs** in fresh accounts
- **Continuous training:** a new month of data in S3 retrains the model automatically, through Step Functions, Glue and SageMaker Pipelines
- **Two quality gates:** must beat the baseline by 5% **and** match the production model (champion-challenger)
- **Approval deploys:** approving in the Model Registry deploys to a live endpoint in about 3.5 minutes
- **Drift and model-quality monitoring:** detected drift on January data (0.20) while confirming accuracy held, so it tells "the data changed" apart from "the model got worse"
- Built my own drift monitoring after AWS closed Model Monitor to new customers

### [Log anomaly detection on an open-source MLOps platform](https://github.com/kolade86/log-anomaly-mlops-platform)
A self-hosted MLOps platform on EKS: versioned data, a training pipeline, quality gates, a model registry, canary releases and monitoring, all built from open-source tools.

- **Release path on EKS:** a one-line pull request pins the model, then an automatic canary checks the new model against the old one on live traffic before it takes over
- **Continuous training:** new data retrained the model by itself, and the gate **rejected it for too many false alarms** (1.87% against a 1% limit)
- **Reproducible:** the same model, to every digit, from **two fresh AWS accounts** and different commits
- **Reliability:** a node drained with **0 failed requests**; a load test of 7,200 requests with 0 failures, p95 under 185 ms
- **Secure supply chain:** signed images with SBOMs, Trivy scans, and models stored without pickle
- DVC, Airflow, MLflow, FastAPI, Argo CD, Argo Rollouts, Prometheus, Terraform

## Technical expertise

| Domain | Technologies |
|---|---|
| Cloud | AWS, GCP |
| Infrastructure as code | Terraform |
| Containers | Kubernetes (EKS), Docker, Helm, Kustomize, ECS Fargate |
| Serverless and event-driven | Lambda, EventBridge, SQS, S3 events, Step Functions, AWS Transfer Family, Serverless Framework |
| CI/CD and GitOps | GitHub Actions (incl. self-hosted runners), GitLab CI/CD, Argo CD, Argo Rollouts (canary) |
| Observability | Prometheus, Grafana, Alertmanager, CloudWatch, Datadog |
| Security | HashiCorp Vault, IAM, RBAC, OIDC, AWS Secrets Manager, External Secrets, EKS Pod Identity, Cosign, Trivy, SBOM |
| Data | RDS PostgreSQL, AWS Glue, ETL pipelines, data validation |
| MLOps and AI | SageMaker Pipelines, Model Registry, MLflow, DVC, Airflow, Evidently, drift and model-quality monitoring, model-aware canary releases, AI agents, LLM integration |
| Programming | Python, Bash, FastAPI |

---

**Open to cloud, MLOps, ML platform and AI infrastructure roles** · [LinkedIn](https://www.linkedin.com/in/ola-odusanya-0653b3291)
