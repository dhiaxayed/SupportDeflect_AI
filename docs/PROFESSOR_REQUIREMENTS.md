# Roadmap acceptance checklist / Suivi du cahier des charges

Reviewed on **13 December 2026** against both language versions of
`Local-Infrastructure-Project-Roadmap-EN-FR (2).docx` and the full project tree.
The English and French sections specify the same three phases, 17 key tasks,
three phase checkpoints and four early decisions. The source SHA-256 is
`3f4a3b8e6a8e9990009e0b5c7e21bf350bee4d3a53caa3a8fc518e7fbfc706f6`.

**15 of 17 key tasks are checked. One of the three phase checkpoints is closed.**
All six jobs passed for the audited application revision `b0ff90b` on `main`.
The designated Linux VM and a clean handover remain unverified. Groq is still
required for answer generation, so the roadmap's zero-cloud criterion remains open.
[Audited commit](https://github.com/dhiaxayed/SupportDeflect_AI/commit/b0ff90bdede9e4a219cd0b4630064bd82003ba01) ·
[GitHub Actions evidence](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003)

The December documentation push exposed new frontend dependency advisories in CI.
The follow-up updated the affected lockfile entries and the local registry audit
reported zero findings. [December verification](TESTING.md#revue-du-cahier-des-charges-du-13-décembre-2026) ·
[Current results on main](https://github.com/dhiaxayed/SupportDeflect_AI/actions/workflows/ci.yml?query=branch%3Amain)

**Bilan.** La phase 1 est validée pour le périmètre applicatif actuel.
La stack conteneurisée et le pipeline ont été vérifiés en CI. Les phases 2 et 3
restent ouvertes jusqu'au déploiement manuel sur la VM Linux cible, à la preuve
de persistance après redémarrage et à la reproduction de l'installation depuis
un clone propre. La génération de réponses dépend encore de Groq.

## Phase 1 — Application / Semaines 1 à 4

- [x] **Requirements and architecture / Cahier des charges et architecture.** The
  application scope, roles, tenant boundaries, service flows and data model are documented.
  [Phase 1 presentation](../README_SUIVI_PHASE_1.md) · [Architecture](ARCHITECTURE.md)
- [x] **Frontend.** Public registration and login, tenant workspaces, the agent
  inbox, widget studio and platform administration use the application API.
  Browser tests cover tenant and platform workflows, session changes and the embedded widget.
  [Routes](../frontend/src/routes/) · [Browser job](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003/job/117355903162)
- [x] **Backend and API / Backend et API.** FastAPI implements ingestion, scoped
  retrieval, widget chat, escalation and administration. Automated tests exercise
  HTTP behavior and tenant boundaries. [API contracts](API.md) · [API routes](../backend/app/routers/) ·
  [Backend job](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003/job/117355903155)
- [x] **Database schema / Schéma de base de données.** SQLAlchemy models and eight
  Alembic migrations define persistent application data through revision `0008`.
  The native path uses SQLite. The container stack uses PostgreSQL with pgvector.
  [Models](../backend/app/models.py) · [Migrations](../backend/alembic/versions/) ·
  [PostgreSQL job](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003/job/117355903165)
- [x] **Authentication / Authentification.** Password hashing, signed sessions,
  tenant-scoped roles, invitation expiry, mandatory initial password change and
  session revocation are implemented and tested. [Security](SECURITY.md) ·
  [Auth routes](../backend/app/routers/auth.py) · [Backend job](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003/job/117355903155)
- [x] **Passing test suite / Suite de tests.** The recorded local release check passed
  192 backend, 65 frontend, 22 Playwright, 8 mailer and 12 operator tests. The six
  hosted jobs for the same application revision also passed.
  [Test ledger](TESTING.md#revue-de-publication-du-17-octobre-2026) ·
  [Full workflow run](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003)

- [x] **Phase 1 checkpoint / Condition de clôture.** The native application ran
  with a persistent database and both workers. The local release evidence covers
  ingestion, sourced answers, human handoff and visitor reply, local SMTP capture
  and account workflows. The browser suite uses controlled AI fixtures. A separate
  disposable check exercised real MiniLM retrieval and a sourced Groq answer.
  [Native acceptance](TESTING.md#instance-native-persistante-du-17-octobre-2026) ·
  [Real AI check](AI.md#verification)

## Phase 2 — Infrastructure / Semaines 5 à 8

- [ ] **Linux and server fundamentals / Fondamentaux Linux et serveur.** SSH,
  host addressing, permissions, Docker service management and operational checks
  are documented. Capture the operator's execution on the target Linux host.
  [VM setup](VM_SETUP.md) · [Runbook](RUNBOOK.md)
- [ ] **Provision the target virtual machine / Provisionner la VM cible.** The
  documented choice is a manual Ubuntu Server 24.04 LTS installation. There is no
  target-VM acceptance record with its identity, OS, resources and network address.
  [Provisioning procedure](VM_SETUP.md#fixed-provisioning-choice)
- [x] **Dockerfile for each application service / Dockerfiles des services.** CI built
  the frontend, backend and mailer images. Migration and ingestion reuse the backend
  image. PostgreSQL/pgvector, Traefik and Mailpit use versioned upstream images.
  [Backend](../backend/Dockerfile) · [Frontend](../frontend/Dockerfile) ·
  [Mailer](../mailer/Dockerfile) · [Containers job](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003/job/117355903206)
- [x] **Docker Compose orchestration / Orchestration Compose.** On the Linux CI
  runner, a single `docker compose up -d --build` brought up the configured
  services, with health checks and a successful migration gate before API and worker startup.
  [Compose configuration](../docker-compose.yml) ·
  [Containers job](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003/job/117355903206)
- [x] **Persistent volumes / Volumes persistants.** Named volumes store PostgreSQL,
  widget assets, captured mail and the model cache. CI verified persistence across
  Compose down/up, full restore onto fresh disposable volumes and writes after restore.
  [Compose volumes](../docker-compose.yml) · [Backup and restore](RUNBOOK.md#backup) ·
  [Containers job](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003/job/117355903206)
- [x] **Container networking / Réseau de conteneurs.** Compose uses edge and data
  networks. The runtime acceptance probe verified service attachments and sole host
  ingress through the proxy. [Compose networks](../docker-compose.yml) ·
  [Acceptance probe](../scripts/verify_stack.py)
- [x] **Mandatory reverse proxy / Reverse proxy obligatoire.** Traefik is the sole
  published ingress and routes the frontend, API/widget and protected mailbox.
  CI verified the actual HTTP routes. The optional TLS overlay passed configuration
  validation. [Routing rules](../infra/traefik/routes.yml) ·
  [Containers job](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003/job/117355903206)

- [ ] **Phase 2 checkpoint / Condition de clôture.** Start the full stack via Compose
  on the provisioned Linux VM. Verify Traefik from a second machine, confirm the
  migration and healthy services, and compare the same persisted records across Compose
  recreation and VM reboot. Capture a disposable restore rehearsal on the target
  infrastructure. [VM verification](VM_SETUP.md#start-and-verify) ·
  [Executable acceptance](RUNBOOK.md#executable-acceptance)

## Phase 3 — Operations / Exploitation · Semaines 9 à 12

- [x] **Git repository and branching model / Dépôt Git et modèle de branches.**
  The documented workflow is feature branch, review, green CI and integration to
  `main`. The previous phase branch and its validated history are on GitHub.
  GitHub reported `main` as unprotected during this audit, so branch discipline
  depends on the team's workflow.
  [Git workflow](../README.md#git-workflow-and-ci) ·
  [Published feature branch](https://github.com/dhiaxayed/SupportDeflect_AI/tree/feature/supportdeflect-v2) ·
  [Feature branch CI](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/38850991816)
- [x] **External configuration / Configuration séparée du code.** Environment
  templates and a configuration generator separate private settings from source.
  The application validates production settings at startup. Actual local environment
  files and the local backup are ignored by Git.
  [Environment template](../.env.example) · [Generator](../scripts/configure.py) ·
  [Ignore rules](../.gitignore)
- [x] **Automated build and test on every push / Build et tests à chaque push.**
  GitHub Actions is configured for pushes and pull requests. On the audited push,
  backend, PostgreSQL, frontend, mailer, browser and container jobs all passed.
  The December push also triggered the workflow and exposed the dependency audit
  failure recorded above. Deployment is manual.
  [Workflow](../.github/workflows/ci.yml) ·
  [Successful push run](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003)
- [x] **README and operator runbook / README et guide d'exploitation.** The repository
  documents setup, verification, migrations, TLS, backup and restore, troubleshooting
  and manual release. [README](../README.md) · [Runbook](RUNBOOK.md) ·
  [Troubleshooting](TROUBLESHOOTING.md)

- [ ] **Phase 3 checkpoint / Condition de clôture.** The hosted pipeline is green for
  the audited application revision. Have a new operator start from a clean clone
  on the target VM, bring up and verify the full stack, and record the manual
  release using an approved Git revision. [VM setup](VM_SETUP.md) ·
  [Manual release](RUNBOOK.md#manual-release)

## Early decisions / Décisions à trancher tôt

- [x] **VM provisioning.** Manual Ubuntu Server installation selected. [VM setup](VM_SETUP.md)
- [x] **Single entry point.** Traefik selected and tested as the only published ingress. [Routing rules](../infra/traefik/routes.yml)
- [x] **Build/test CI with manual deployment.** The workflow builds and tests. The operator runs the documented deployment. [Workflow](../.github/workflows/ci.yml) · [Manual release](RUNBOOK.md#manual-release)
- [x] **A checkpoint for each phase.** The three checkpoints above record separate application, infrastructure and operations evidence.

## Final success criteria / Critères de réussite

- [x] **Working, containerized application.** Native application evidence and a
  successful Linux CI stack run cover this part of the roadmap.
  [Test ledger](TESTING.md) · [Containers job](https://github.com/dhiaxayed/SupportDeflect_AI/actions/runs/39018674003/job/117355903206)
- [ ] **Reproducible operation on the designated infrastructure.** The target
  Linux VM deployment, reboot, restore and documented clean-clone handover are
  still due. [VM setup](VM_SETUP.md) · [Runbook](RUNBOOK.md)
- [ ] **No cloud dependency / Sans dépendance au cloud.** PostgreSQL, embeddings,
  assets and mail capture run locally. The production configuration requires Groq
  for answer generation and sends the question and selected context to that service.
  To satisfy the literal requirement, run generation locally and verify a sourced
  answer with external network access disabled after provisioning.
  [AI runtime boundary](AI.md#runtime-and-data-boundary) ·
  [Provider configuration](../backend/app/core/config.py)
