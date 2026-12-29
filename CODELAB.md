id: antigravity-cli-cicd-cloudrun
summary: Build and verify an Antigravity CLI, Cloud Build, Cloud Deploy, Cloud Run canary, and Cloud Monitoring pipeline.
categories: Cloud, DevOps, AI
environments: Web
status: Draft
feedback link: https://github.com/tohweizhong/codelab-antigravity-cli-cicd-cloudrun/issues
authors: Weizhong Toh
keywords: docType:Codelab,category:Cloud,category:AiAndMachineLearning,product:GoogleCloud,product:CloudRun,product:CloudBuild,product:CloudDeploy,product:ArtifactRegistry,product:Antigravity,language:Python

# Antigravity CLI, CI/CD, and Cloud Run Canary Pipeline

## Overview & Objectives
Duration: 0:03:00

In this codelab, you build and verify a guarded software delivery pipeline on Google Cloud (default region `us-central1`). Every Cloud Run service uses `minScale: "0"` so idle compute costs stay near zero.

![Guarded CI/CD and Cloud Run canary pipeline architecture](images/antigravity-cli-cicd-cloudrun-architecture.png)

### What you will learn
* How to block direct commits to `main` and guard headless Antigravity CLI (`agy -p`) PR reviews against silent tool denials.
* How to run unit tests, AST security scans, and Artifact Analysis Container Scanning inside Cloud Build.
* How to gate production releases with Cloud Deploy `requireApproval: true`, roll out a 20% Cloud Run canary, and revert safely.
* How to alert on Cloud Run `5xx` errors with Cloud Monitoring and remove all temporary cloud resources cleanly.

### What you will build
* A Python 3.12 HTTP service (`app/main.py`) with `/`, `/healthz`, `/version`, and `/error` endpoints.
* A read-only `.gemini/antigravity-cli/settings.json` policy and `scripts/agy_pr_review.py` wrapper.
* A `cloudbuild.yaml` pipeline feeding a two-stage Cloud Deploy pipeline (`staging` -> `prod`).
* A Cloud Monitoring `5xx` alert policy and an idempotent `scripts/cleanup.sh` script.

### Prerequisites
* A Google Cloud project with Owner or Editor IAM rights and billing enabled.
* `gcloud` CLI authenticated (`gcloud auth login` and `gcloud config set project <PROJECT_ID>`).
* Python 3.12+ with `pytest` and `ruff` for local checks.

> aside negative
> Never run Cloud Run tests with `min-instances > 0` in a shared sandbox project. Keep `autoscaling.knative.dev/minScale: "0"` on both `staging` and `prod`.

## Configure Feature-Branch Rules and Antigravity CLI Guardrails
Duration: 0:05:00

Feature branches stop unreviewed code from reaching `main`. Headless Antigravity CLI (`agy -p`) reviews pull request diffs in read-only plan mode.

In this codelab, you run both guardrail checks **locally** in your terminal. You do not need to open a pull request or watch GitHub Actions.

### Clone the reference repository
Clone the `codelab-antigravity-cli-cicd-cloudrun` repository (or click **Use this template** on GitHub) and enter the folder:

```bash
git clone https://github.com/tohweizhong/codelab-antigravity-cli-cicd-cloudrun.git
cd codelab-antigravity-cli-cicd-cloudrun
```

### Explore the repository layout
Inspect the project folders before running the scripts:

```text
codelab-antigravity-cli-cicd-cloudrun/
├── .gemini/antigravity-cli/settings.json     # Read-only Antigravity CLI permissions
├── .github/workflows/feature-branch-ci.yml   # Optional GitHub Actions PR workflow
├── app/                                      # Python 3.12 HTTP service and Alpine Dockerfile
├── tests/                                    # Unit tests for app routes and CI guards (8 tests)
├── scripts/
│   ├── check_feature_branch.sh               # Rejects main/master, requires feat|fix|chore|ci/*
│   ├── agy_pr_review.py                      # Fails CI on silent agy -p tool denials
│   ├── static_scan.py                        # AST and secret hygiene scan
│   └── cleanup.sh                            # Deletes all temporary lab resources
├── cloudbuild.yaml                           # 5-step Cloud Build + Container Scanning pipeline
├── clouddeploy/                              # Delivery pipeline, staging/prod targets, Skaffold
├── monitoring/alert-policy.json              # Cloud Run 5xx alert policy
├── images/                                   # Codelab screenshots and diagram
├── pyproject.toml                            # pytest and ruff configuration
└── LICENSE                                   # Apache License 2.0
```

### Verify feature-branch naming rules
Run `scripts/check_feature_branch.sh` to enforce `feat/*`, `fix/*`, `chore/*`, or `ci/*` branch names and reject `main` or `master`:

```bash
bash scripts/check_feature_branch.sh main || echo "Blocked main as expected"
bash scripts/check_feature_branch.sh feat/canary-health-route
```

### Guard against silent Antigravity CLI denials
When a restrictive `.gemini/antigravity-cli/settings.json` rule blocks a shell command, `agy -p` can exit `0` with `"status": "SUCCESS"`, a non-empty `denied_actions` list, and an empty `response`.

Inspect `scripts/agy_pr_review.py`:

```bash
python3 - <<'PY'
from scripts.agy_pr_review import validate_agy_envelope
ok, errs = validate_agy_envelope({"status": "SUCCESS", "denied_actions": ["command(git diff)"], "response": ""})
print("Valid:", ok, "Errors:", errs)
PY
```

> aside positive
> Always fail CI when `denied_actions` is non-empty or `response` is blank. The file `.github/workflows/feature-branch-ci.yml` is an optional reference workflow for learners who click **Use this template** later. On a real pull request, its `branch-and-tests` job runs automatically, while `agy-pr-review` runs only after you set the repository variables `GCP_WIF_PROVIDER`, `GCP_SA_EMAIL`, and `GCP_PROJECT_ID`.

Confirm both guardrails match the expected output below:

![Terminal output verifying feature-branch blocking and silent Antigravity CLI denial detection](images/antigravity-cli-cicd-cloudrun-branch-cli-guards.png)

## Run Local Tests and Static Security Scans
Duration: 0:04:00

Create a Python virtual environment if `pytest` and `ruff` are not installed yet:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pytest==8.3.4 ruff==0.8.4
```

Run unit tests, lint checks, and AST secret scans locally before submitting code to Cloud Build.

```bash
pytest -v
ruff check app tests scripts
python3 scripts/static_scan.py .
```

Confirm that all `8` unit tests pass, zero `ruff` findings appear, and the scan prints `Static and secret scan passed with 0 findings.`

![Terminal output showing 8 passing unit tests, clean ruff check, and zero static scan findings](images/antigravity-cli-cicd-cloudrun-local-checks.png)

> aside positive
> `app/Dockerfile` uses `python:3.12-alpine` as non-root user `10001` with only the Python 3.12 standard library. That keeps the image small (`~17 MB`) and avoids Debian base-image CVEs.

## Enable APIs, IAM, and Cloud Build CI/CD
Duration: 0:08:00

Enable the required Google Cloud services, create an Artifact Registry repository in `us-central1` (or your chosen `REGION`), and grant IAM roles to the Compute Engine default service account.

```bash
export PROJECT_ID="YOUR_PROJECT_ID"
export REGION="us-central1"
export PROJECT_NUMBER="$(gcloud projects describe "${PROJECT_ID}" --format='value(projectNumber)')"

gcloud services enable \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com \
  clouddeploy.googleapis.com \
  containerscanning.googleapis.com \
  monitoring.googleapis.com \
  run.googleapis.com \
  --project="${PROJECT_ID}"

gcloud artifacts repositories create antigravity-cicd-repo \
  --repository-format=docker \
  --location="${REGION}" \
  --project="${PROJECT_ID}"
```

### Grant Cloud Build and Cloud Deploy IAM roles
Newer Google Cloud projects execute Cloud Build using `<PROJECT_NUMBER>-compute@developer.gserviceaccount.com` instead of the legacy `@cloudbuild.gserviceaccount.com` identity. Grant deployment and scan roles to the compute service account, and bind `roles/iam.serviceAccountUser` on that service account only:

```bash
export COMP_SA="${PROJECT_NUMBER}-compute@developer.gserviceaccount.com"
for role in roles/artifactregistry.writer roles/clouddeploy.releaser \
            roles/clouddeploy.jobRunner roles/run.developer \
            roles/containeranalysis.occurrences.viewer \
            roles/logging.logWriter roles/cloudbuild.builds.builder; do
  gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
    --member="serviceAccount:${COMP_SA}" \
    --role="${role}" --quiet
done

gcloud iam service-accounts add-iam-policy-binding "${COMP_SA}" \
  --member="serviceAccount:${COMP_SA}" \
  --role="roles/iam.serviceAccountUser" \
  --project="${PROJECT_ID}" \
  --quiet
```

> aside negative
> This codelab uses the default Compute Engine service account in a temporary sandbox project to keep the steps short. For production pipelines, create a dedicated user-managed service account and set `executionConfigs` on each Cloud Deploy target instead.

### Apply Cloud Deploy pipeline and submit v1.0.0
Replace `PROJECT_ID` and `REGION` in a temporary copy of `clouddeploy/targets.yaml`, apply the pipeline and targets, and submit `v1.0.0` via Cloud Build:

```bash
sed -e "s/PROJECT_ID/${PROJECT_ID}/g" -e "s/REGION/${REGION}/g" clouddeploy/targets.yaml > /tmp/targets.yaml
gcloud deploy apply --file=clouddeploy/pipeline.yaml --region="${REGION}" --project="${PROJECT_ID}"
gcloud deploy apply --file=/tmp/targets.yaml --region="${REGION}" --project="${PROJECT_ID}"
rm -f /tmp/targets.yaml

gcloud builds submit . \
  --project="${PROJECT_ID}" \
  --region="${REGION}" \
  --config=cloudbuild.yaml \
  --substitutions=_REGION="${REGION}",_AR_REPO=antigravity-cicd-repo,_SERVICE=antigravity-demo-app,_APP_VERSION=v1.0.0,_PIPELINE=antigravity-cloudrun-pipeline,_RELEASE_NAME=rel-v1-0-0
```

> aside negative
> `gcloud artifacts docker images scan` requires the `local-extract` component that `cloud-sdk:slim` omits. `cloudbuild.yaml` instead enables Container Scanning on Artifact Registry and polls `--show-occurrences` until `FINISHED_SUCCESS`, failing on any `CRITICAL` CVE.

### Verify Cloud Build and Artifact Registry
Open **Cloud Build > History** in your `REGION` (`us-central1`) and confirm all five build steps show green checkmarks:

![Cloud Build summary showing all five steps passing for v1.0.0](images/antigravity-cli-cicd-cloudrun-cloudbuild-v1.png)

Open **Artifact Registry > antigravity-cicd-repo > antigravity-demo-app** to inspect image sizes and Container Scanning results. At this stage you see `v1.0.0` (`v2.0.0` appears in the next step). Non-`CRITICAL` findings in the upstream base image still allow the build to pass because the gate blocks only `CRITICAL` CVEs:

![Artifact Registry showing v1.0.0 and v2.0.0 images scanned with Container Analysis](images/antigravity-cli-cicd-cloudrun-ar-scan.png)

## Approve Cloud Deploy and Verify the 20% Cloud Run Canary
Duration: 0:10:00

Cloud Deploy automatically deploys `rel-v1-0-0` to `staging`, then pauses before `prod` because `requireApproval: true` is set on the `prod` target.

### Approve v1.0.0 baseline to production
Wait until `rel-v1-0-0-to-staging-0001` reaches `SUCCEEDED` (about `20` to `30` seconds), then promote `rel-v1-0-0` to `prod`:

```bash
gcloud deploy rollouts list \
  --delivery-pipeline=antigravity-cloudrun-pipeline \
  --release=rel-v1-0-0 \
  --region="${REGION}" \
  --project="${PROJECT_ID}"

gcloud deploy releases promote \
  --delivery-pipeline=antigravity-cloudrun-pipeline \
  --release=rel-v1-0-0 \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --quiet
```

Open **Cloud Deploy > Delivery pipelines > antigravity-cloudrun-pipeline** to confirm `staging` holds `rel-v1-0-0` and `prod` pauses at **1 pending** for manual approval:

![Cloud Deploy pipeline pausing for manual approval before prod](images/antigravity-cli-cicd-cloudrun-deploy-approval.png)

Approve the `prod` rollout and advance it to `stable`:

```bash
gcloud deploy rollouts approve rel-v1-0-0-to-prod-0001 \
  --delivery-pipeline=antigravity-cloudrun-pipeline \
  --release=rel-v1-0-0 \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --quiet

# First deployment skips canary-20 and waits to advance into stable:
gcloud deploy rollouts advance rel-v1-0-0-to-prod-0001 \
  --phase-id=stable \
  --delivery-pipeline=antigravity-cloudrun-pipeline \
  --release=rel-v1-0-0 \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --quiet
```

When no prior `prod` revision exists, Cloud Deploy skips the canary percentage and deploys `v1.0.0` directly to 100% in the `stable` phase.

### Release v2.0.0 and verify the 20% canary split
Submit `v2.0.0` through Cloud Build, promote to `prod`, and approve the `prod` rollout:

```bash
gcloud builds submit . \
  --project="${PROJECT_ID}" \
  --region="${REGION}" \
  --config=cloudbuild.yaml \
  --substitutions=_REGION="${REGION}",_AR_REPO=antigravity-cicd-repo,_SERVICE=antigravity-demo-app,_APP_VERSION=v2.0.0,_PIPELINE=antigravity-cloudrun-pipeline,_RELEASE_NAME=rel-v2-0-0

gcloud deploy releases promote \
  --delivery-pipeline=antigravity-cloudrun-pipeline \
  --release=rel-v2-0-0 \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --quiet

gcloud deploy rollouts approve rel-v2-0-0-to-prod-0001 \
  --delivery-pipeline=antigravity-cloudrun-pipeline \
  --release=rel-v2-0-0 \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --quiet
```

Once the `canary-20` phase completes (about `20` to `30` seconds after approval), inspect Cloud Run traffic splitting:

```bash
gcloud run services describe antigravity-demo-prod \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --format="table(status.traffic.revisionName,status.traffic.percent)"
```

Confirm that Cloud Run routes `80%` of traffic to the `v1.0.0` revision and `20%` to the `v2.0.0` revision.

In **Cloud Deploy**, confirm `prod` pauses at `rel-v2-0-0 at canary-20` with the **Advance to stable** option ready:

![Cloud Deploy pipeline showing rel-v2-0-0 active at canary-20 on prod](images/antigravity-cli-cicd-cloudrun-deploy-canary.png)

In **Cloud Run > antigravity-demo-prod > Revision History**, confirm the live `80%` / `20%` traffic split across the two revisions:

![Cloud Run Revision History showing 80% traffic on v1.0.0 and 20% traffic on v2.0.0](images/antigravity-cli-cicd-cloudrun-cloudrun-canary-80-20.png)

## Revert the Canary Rollout and Verify Cloud Monitoring Alerts
Duration: 0:08:00

Create the Cloud Monitoring `5xx` alert policy and verify rolling back the 20% canary to `v1.0.0`.

### Create the Cloud Monitoring 5xx alert policy
```bash
gcloud monitoring policies create \
  --policy-from-file=monitoring/alert-policy.json \
  --project="${PROJECT_ID}"
```

Open **Monitoring > Alerting > Policies** and select **Cloud Run 5xx Error Alert - antigravity-demo-prod**. Confirm the **Policy details** page shows **Enabled** with a threshold of `> 0` over `60s`:

![Cloud Monitoring alert policy for Cloud Run 5xx count greater than zero over 60 seconds](images/antigravity-cli-cicd-cloudrun-monitoring-alert.png)

### Revert the 20% canary back to v1.0.0
Cancel the in-progress canary rollout (`rel-v2-0-0-to-prod-0001`) and roll `prod` back to `rel-v1-0-0` using `--starting-phase-id=stable` so traffic returns to 100% `v1.0.0` immediately:

```bash
gcloud deploy rollouts cancel rel-v2-0-0-to-prod-0001 \
  --delivery-pipeline=antigravity-cloudrun-pipeline \
  --release=rel-v2-0-0 \
  --region="${REGION}" \
  --project="${PROJECT_ID}"

gcloud deploy targets rollback prod \
  --delivery-pipeline=antigravity-cloudrun-pipeline \
  --release=rel-v1-0-0 \
  --starting-phase-id=stable \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --quiet

# Because prod sets requireApproval: true, approve the rollback rollout:
gcloud deploy rollouts approve rel-v1-0-0-to-prod-0002 \
  --delivery-pipeline=antigravity-cloudrun-pipeline \
  --release=rel-v1-0-0 \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --quiet
```

Wait about `20` to `30` seconds for the rollback rollout to finish, then confirm 100% of traffic returned to the `v1.0.0` revision:

```bash
gcloud run services describe antigravity-demo-prod \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --format="table(status.traffic.revisionName,status.traffic.percent)"
```

In **Cloud Run > antigravity-demo-prod > Revision History**, confirm `v1.0.0` serves `100%` of traffic and `v2.0.0` serves `0%`:

![Cloud Run Revision History showing 100% traffic restored to v1.0.0 and 0% on v2.0.0](images/antigravity-cli-cicd-cloudrun-cloudrun-rollback-100.png)

> aside positive
> Both Cloud Run services stay authenticated by default (no `allUsers` invoker). To simulate a `5xx` alert yourself, run `curl -H "Authorization: Bearer $(gcloud auth print-identity-token)" <PROD_SERVICE_URL>/error`.

## Clean Up Temporary Resources & Summary
Duration: 0:03:00

Delete every temporary Cloud Monitoring policy, Cloud Deploy pipeline and target, Cloud Run service, and Artifact Registry repository when verification finishes.

```bash
PROJECT_ID="${PROJECT_ID}" REGION="${REGION}" bash scripts/cleanup.sh
```

Verify that `cleanup.sh` prints zero remaining `antigravity-demo` Cloud Run services, zero `antigravity-cloudrun-pipeline` pipelines, zero `antigravity-cicd-repo` repositories, and zero alert policies.

### Congratulations
You verified a complete DevOps pipeline combining feature-branch gates, headless Antigravity CLI denial checks, Cloud Build tests and vulnerability scans, Cloud Deploy approvals, Cloud Run `20%` canary and rollback, and Cloud Monitoring `5xx` alerting.
