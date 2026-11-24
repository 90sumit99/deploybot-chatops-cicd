# DeployBot

DeployBot is a ChatOps CI/CD capstone: an authorised Telegram command starts Jenkins, which tests, builds, deploys and health-checks a versioned Docker image. Failed deployments roll back automatically.

```
Telegram → Node bot → Jenkins → Docker → deploybot-app
                         ↘ Prometheus/Grafana
```

Start with [the runbook](docs/RUNBOOK.md). Commands: `/deploy v2`, `/deploy v3 broken`, `/rollback`, `/status`, `/history`, `/logs`, `/whoami`, `/help`.
