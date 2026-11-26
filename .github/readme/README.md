# CI/CD Pipeline

BlockScore uses a single GitHub Actions workflow, [`cicd.yml`](../workflows/cicd.yml), to validate every change. It contains nine jobs: one formatting gate followed by eight jobs that run in parallel and cover the backend, AI service, smart contracts, web app, mobile app, documentation, infrastructure, and shell scripts. See the [root README](../../README.md) for the project overview.

## Triggers

| Trigger             | Scope                          | Purpose                                         |
| :------------------ | :----------------------------- | :---------------------------------------------- |
| `push`              | `main` and `develop`           | Validate every commit that lands on a main line |
| `pull_request`      | Targeting `main` and `develop` | Block merges that fail any check                |
| `workflow_dispatch` | Any branch, run manually       | On-demand execution                             |

## Pipeline Overview

```mermaid
flowchart LR
    cq["1. Code Quality Checks"] --> be["2. Backend Test & Build"]
    cq --> ai["3. AI Models Test & Validation"]
    cq --> sc["4. Smart Contract Compile & Test"]
    cq --> web["5. Web-Frontend Test & Build"]
    cq --> mob["6. Mobile-Frontend Test & Build"]
    cq --> docs["7. Docs Validation"]
    cq --> infra["8. Infrastructure Validation"]
    cq --> scripts["9. Scripts Validation"]
```

| #   | Job ID                        | Display name                  | Depends on     | Timeout    | Runtime                                 |
| :-- | :---------------------------- | :---------------------------- | :------------- | :--------- | :-------------------------------------- |
| 1   | `code_quality`                | Code Quality Checks           | None           | Default    | Python 3.11, Node 20                    |
| 2   | `backend_test_build`          | Backend Test & Build          | `code_quality` | Default    | Python 3.11, Docker                     |
| 3   | `ai_models_test`              | AI Models Test & Validation   | `code_quality` | 45 minutes | Python 3.11                             |
| 4   | `blockchain_tests`            | Smart Contract Compile & Test | `code_quality` | Default    | Node 20                                 |
| 5   | `web-frontend_test_and_build` | Web-Frontend Test & Build     | `code_quality` | Default    | Node 20                                 |
| 6   | `mobile_frontend`             | Mobile-Frontend Test & Build  | `code_quality` | Default    | Node 20                                 |
| 7   | `docs_validation`             | Docs Validation               | `code_quality` | 10 minutes | Node 20, Python 3.11                    |
| 8   | `infrastructure_validation`   | Infrastructure Validation     | `code_quality` | 30 minutes | Python 3.11, Terraform, Ansible, Docker |
| 9   | `scripts_validation`          | Scripts Validation            | `code_quality` | 10 minutes | Python 3.11                             |

If Code Quality Checks fails, none of the other eight jobs start, so formatting problems fail the run before any heavy dependencies are installed.

## Job 1: Code Quality Checks

| Stage                 | Control area          | Detail                                                                                               |
| :-------------------- | :-------------------- | :--------------------------------------------------------------------------------------------------- |
| Source integrity      | Checkout              | Full repository checkout with complete Git history (`fetch-depth: 0`)                                |
| Python runtime        | Standardization       | Python 3.11 with `autoflake` and `black==25.11.0` (pinned so a new release cannot change formatting) |
| Python hygiene        | Unused code           | `autoflake --remove-all-unused-imports --remove-unused-variables --recursive --check .`              |
| Python style          | Formatting            | `black . --check` across the whole repository                                                        |
| Node runtime          | Standardization       | Node.js 20 with `prettier` and `prettier-plugin-solidity` installed globally                         |
| Repository formatting | Prettier              | Checks `js`, `jsx`, `ts`, `tsx`, `json`, `html`, `css`, `md`, `sol`, `yml`, and `yaml` files         |
| Compliance gate       | Fail on any deviation | Both checks are non-mutating, so a formatting difference fails the job instead of rewriting code     |

## Job 2: Backend Test & Build

| Stage                | Control area     | Detail                                                                                                                                            |
| :------------------- | :--------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| Environment          | Dependencies     | Python 3.11 with pip caching keyed on `code/backend/requirements.txt`; installs `pytest`, `pytest-cov`, and `pytest-asyncio` separately           |
| Tests                | Backend suite    | `pytest tests/ --tb=short --strict-markers -v --cov=. --cov-report=xml:coverage.xml` from `code/backend`                                          |
| Reporting            | Coverage         | Uploads `backend-coverage-report` (`coverage.xml`) on every run, even when tests fail, kept for 30 days                                           |
| Image build          | Backend image    | Builds `code/backend/Dockerfile` with `code/backend` as the context, tagged `blockscore-backend:ci-<sha>`, with a GitHub Actions layer cache      |
| Runtime verification | Smoke test       | Starts the image with `FLASK_ENV=production` and freshly generated 32-byte secrets, then polls `/api/health` (up to 30 attempts, 2 seconds apart) |
| Security             | Weak secret gate | Starts the image again in production with placeholder secrets and requires it to fail with the message "Refusing to start in production"          |
| Cleanup              | Container        | Prints container logs when a step fails and always removes the smoke test container                                                               |
| Reporting            | Image artifact   | Exports the image with `docker save`, compresses it to `backend-image.tar.gz`, and uploads `backend-docker-image` on success, kept for 7 days     |

## Job 3: AI Models Test & Validation

| Stage             | Control area        | Detail                                                                                                                                                                             |
| :---------------- | :------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Environment       | Import path         | `PYTHONPATH` points at `code/ai_models`, because the service is imported as the top-level package `src` (and `wsgi`)                                                               |
| Dependencies      | Pinned requirements | Installs `code/ai_models/requirements.txt` plus `pytest` and `pytest-cov`, with pip caching. The optional `shap` library (`requirements-research.txt`) is not installed            |
| Static validation | Byte-compile        | `python -m compileall -q code/ai_models` over the API, scoring, training, research, `wsgi`, and test sources                                                                       |
| Static validation | Import verification | Imports 14 modules, including `src.api`, `src.scoring.service`, `src.scoring.registry`, `src.training`, `src.research.credit_ensemble`, and `wsgi`, and prints the package version |
| Tests             | AI service suite    | `pytest tests/` from `code/ai_models` with `--cov=src`, a terminal report that skips fully covered files, and an XML report                                                        |
| Reporting         | Coverage            | Uploads `ai-models-coverage-report` on every run (a missing file is tolerated), kept for 30 days                                                                                   |

## Job 4: Smart Contract Compile & Test

| Stage        | Control area   | Detail                                                                                                 |
| :----------- | :------------- | :----------------------------------------------------------------------------------------------------- |
| Environment  | Node runtime   | Node.js 20 with npm caching keyed on `code/blockchain/package-lock.json`, running in `code/blockchain` |
| Dependencies | Locked install | `npm ci`                                                                                               |
| Compile      | Hardhat        | `npm run compile` compiles every contract                                                              |
| Tests        | Hardhat        | `npm test` runs the contract test suite                                                                |
| Reporting    | Artifact       | Uploads `blockchain-artifacts` (`code/blockchain/artifacts/`) on success, kept for 7 days              |

## Job 5: Web-Frontend Test & Build

| Stage        | Control area   | Detail                                                                                                              |
| :----------- | :------------- | :------------------------------------------------------------------------------------------------------------------ |
| Environment  | Node runtime   | Node.js 20 with npm caching keyed on `web-frontend/package-lock.json`, running in the `web-frontend` directory      |
| Dependencies | Locked install | `npm ci --legacy-peer-deps`, which installs exactly what the lock file pins and tolerates peer dependency conflicts |
| Tests        | Vitest         | `CI=true npm test`                                                                                                  |
| Build        | Production     | `CI=false npm run build` (Vite)                                                                                     |
| Reporting    | Artifact       | Uploads `frontend-dist` on success, kept for 7 days                                                                 |

## Job 6: Mobile-Frontend Test & Build

| Stage        | Control area   | Detail                                                                          |
| :----------- | :------------- | :------------------------------------------------------------------------------ |
| Environment  | Node runtime   | Node.js 20 with npm caching keyed on `mobile-frontend/package-lock.json`        |
| Dependencies | Locked install | `npm ci --legacy-peer-deps` in `mobile-frontend`                                |
| Tests        | Jest           | `npm run test:ci` (coverage, no watch mode, forced exit)                        |
| Build        | Expo web       | `CI=false npm run build:web`, which runs `expo export --platform web`           |
| Reporting    | Artifact       | Uploads `mobile-web-dist` (`mobile-frontend/dist/`) on success, kept for 7 days |

## Job 7: Docs Validation

| Stage             | Control area             | Detail                                                                                                                                                                                             |
| :---------------- | :----------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Markdown linting  | markdownlint-cli2 0.24.0 | Lints `docs/**/*.md` and the root `README.md`. Line length (MD013) is left to Prettier and a short list of inline HTML elements is allowed for badges and images. Every other default rule applies |
| Link integrity    | lychee 0.24.2 (offline)  | Checks internal links and heading anchors in `docs/**/*.md`, `README.md`, `scripts/README.md`, `infrastructure/README.md`, and `.github/readme/README.md`                                          |
| Code samples      | Syntax validation        | Parses fenced `python` blocks with `ast`, checks `bash`, `sh`, and `shell` blocks with `bash -n`, and parses `json` blocks in `docs/` and the root `README.md`                                     |
| Script docs       | Consistency              | Every `scripts/*.sh` must appear as a code span in `docs/CLI.md`, and every script documented there must exist                                                                                     |
| Docs index        | Consistency              | Every page in `docs/` and `docs/examples/` must be linked from `docs/README.md`                                                                                                                    |
| Repository weight | Size warning             | Warns (does not fail) about files in `docs/` larger than 5 MB, which currently includes the BMP hero image                                                                                         |
| External links    | Advisory                 | Checks external links with 2 retries and a 20 second timeout, accepting `2xx` and `429`; marked `continue-on-error`, so it never fails the job                                                     |

## Job 8: Infrastructure Validation

Tool versions are pinned in the job: Kubernetes schemas 1.28.0, kubeconform 0.7.0, hadolint 2.15.1, Terraform 1.6.6, and TFLint v0.65.0. Python tooling comes from `infrastructure/requirements-ci.txt`, and `ANSIBLE_CONFIG` points at `infrastructure/ansible/ansible.cfg`.

| Stage      | Control area       | Detail                                                                                                                                                                                                                                     |
| :--------- | :----------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Terraform  | Formatting         | `terraform fmt -check -recursive -diff` in `infrastructure/terraform`                                                                                                                                                                      |
| Terraform  | Validation         | `terraform init -backend=false -input=false`, then `terraform validate`                                                                                                                                                                    |
| Terraform  | Variable wiring    | Every variable declared in `variables.tf` must be used in `main.tf` or `outputs.tf`, and every key in an environment `terraform.tfvars` (or the example file) must be declared                                                             |
| Terraform  | Linting            | `tflint --recursive --minimum-failure-severity=error` fails on errors and prints warnings                                                                                                                                                  |
| Kubernetes | Template rendering | The manifests in `kubernetes/base` are Go templates, so a Python renderer fills them from each environment's `values.yaml` for `dev`, `staging`, and `prod`, and flags undefined values, unsupported expressions, and malformed delimiters |
| Kubernetes | Schema validation  | `kubeconform -strict` against the 1.28.0 schemas on every rendered environment                                                                                                                                                             |
| Kubernetes | Semantic checks    | ConfigMap hosts (`REDIS_HOST`, `DATABASE_HOST`, and the `API_URL` host) must match a real Service, every referenced Secret and ConfigMap must exist, and every Service selector must match a workload                                      |
| Kubernetes | Environment parity | The three `values.yaml` files must define exactly the same keys, and the `prod` image tags must be pinned instead of `latest`                                                                                                              |
| Ansible    | Syntax             | Installs collections from `requirements.yml`, then `ansible-playbook --syntax-check playbooks/main.yml` (using the example inventory when `hosts.yml` is not tracked)                                                                      |
| Ansible    | Host matching      | `ansible-playbook --list-hosts` must show at least one host for every play                                                                                                                                                                 |
| Ansible    | Linting            | `ansible-lint --offline --profile min`, which requires content to load but does not enforce full style rules                                                                                                                               |
| Ansible    | References         | Every `template` source and every `include_tasks` or `import_tasks` file named in a role must exist                                                                                                                                        |
| Ansible    | Template rendering | Renders the `database` and `webserver` role templates with Ansible's own engine, which catches undefined variables and template syntax errors, and requires `my.cnf` and `nginx.conf` to be produced                                       |
| YAML       | yamllint           | Lints `kubernetes/base`, `ansible`, and both Compose files with the `relaxed` ruleset, line length and truthy checks disabled                                                                                                              |
| Docker     | Compose validation | Copies `docker/.env.example` to `docker/.env`, then runs `docker compose config --quiet` for the base file and for the base plus `docker-compose.dev.yml` override                                                                         |
| Docker     | Dockerfile linting | `hadolint --failure-threshold error` on `Dockerfile.backend`, `Dockerfile.frontend`, and `Dockerfile.proxy`                                                                                                                                |
| Docker     | Proxy image build  | Builds `Dockerfile.proxy` (not pushed) tagged `blockscore/proxy:ci-<sha>` with a GitHub Actions layer cache; the application images are built elsewhere                                                                                    |
| Secrets    | Hard-coded secrets | Scans `terraform`, `kubernetes`, and `ansible` for password, secret, API key, and private key patterns, ignoring `.example` files, placeholders, and comment lines                                                                         |

## Job 9: Scripts Validation

| Stage        | Control area      | Detail                                                                                                                                                                                   |
| :----------- | :---------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Static check | ShellCheck        | `shellcheck --severity=warning` on every tracked `*.sh` file; warnings and errors fail the job (`shellcheck-py==0.11.0.1`)                                                               |
| Static check | Stricter findings | Advisory: `shellcheck --severity=info`, marked `continue-on-error`                                                                                                                       |
| Syntax       | `bash -n`         | Parses every tracked shell script and requires a `bash` or `sh` shebang on the first line                                                                                                |
| Repository   | Executable bit    | Every tracked `*.sh` file must be mode `100755` in Git; the error message shows the `git update-index --chmod=+x` fix                                                                    |
| Runtime      | `--help` smoke    | Runs `--help` with a 30 second timeout on `code_quality_check`, `component_restart`, `multi_component_build`, and `smart_contract_deploy`, and requires exit code 0 with a usage message |
| Safety       | Clean tree        | Fails if any `--help` run modifies the working tree                                                                                                                                      |
| Scope note   | Excluded scripts  | `run_blockscore`, `lint-all`, `setup_blockscore_env`, and `unified_env_setup` are not smoke tested, because they start services or run tooling instead of printing usage                 |

## Artifacts

| Artifact                    | Produced by                   | Contents                      | Retention |
| :-------------------------- | :---------------------------- | :---------------------------- | :-------- |
| `backend-coverage-report`   | Backend Test & Build          | `code/backend/coverage.xml`   | 30 days   |
| `backend-docker-image`      | Backend Test & Build          | `backend-image.tar.gz`        | 7 days    |
| `ai-models-coverage-report` | AI Models Test & Validation   | `code/ai_models/coverage.xml` | 30 days   |
| `blockchain-artifacts`      | Smart Contract Compile & Test | `code/blockchain/artifacts/`  | 7 days    |
| `frontend-dist`             | Web-Frontend Test & Build     | `web-frontend/dist/`          | 7 days    |
| `mobile-web-dist`           | Mobile-Frontend Test & Build  | `mobile-frontend/dist/`       | 7 days    |

## Advisory Steps

These steps report problems without failing the pipeline (`continue-on-error: true`):

| Job                | Step                               |
| :----------------- | :--------------------------------- |
| Docs Validation    | External link check                |
| Scripts Validation | ShellCheck stricter style findings |

## Reproducing the Checks Locally

```bash
# Job 1: formatting (from the repository root)
pip install autoflake black==25.11.0
autoflake --remove-all-unused-imports --remove-unused-variables --recursive --check .
black . --check
npm install -g prettier prettier-plugin-solidity
prettier --plugin="$(npm root -g)/prettier-plugin-solidity/dist/index.js" \
  --check "**/*.{js,jsx,ts,tsx,json,html,css,md,sol,yml,yaml}"

# Job 2: backend tests (from code/backend)
pytest tests/ --tb=short --strict-markers --cov=.

# Job 3: AI service tests (from code/ai_models)
PYTHONPATH=. pytest tests/ --cov=src

# Job 4: smart contracts (from code/blockchain)
npm ci && npm run compile && npm test

# Job 5: web frontend (from web-frontend)
npm ci --legacy-peer-deps && CI=true npm test && npm run build

# Job 6: mobile frontend (from mobile-frontend)
npm ci --legacy-peer-deps && npm run test:ci && npm run build:web

# Job 8: Compose checks (from infrastructure)
cp docker/.env.example docker/.env
docker compose config --quiet

# Job 9: shell scripts (from the repository root)
git ls-files -z '*.sh' | xargs -0 shellcheck --severity=warning
```
