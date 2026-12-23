# Awesome-Internal-Service-Catalog

# Awesome-Internal-Service-Catalog

# Top Internal Service Catalog Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Internal Developer Portals (IDPs), Software Catalogs, Service Ownership, Production Readiness Scorecards & Golden Path Scaffolding*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Internal Service Catalogs**. These platforms establish a single source of truth for microservices, APIs, data pipelines, libraries, and cloud resources—tracking team ownership, on-call rotations, live DORA metrics, API specs (OpenAPI/AsyncAPI/gRPC), production readiness scorecards, and self-service Golden Path scaffolding.

**Examples** include Datadog Service Catalog, Backstage (Spotify), Cortex, OpsLevel, Port, Compass (Atlassian), Roadie, Configure8, Sleuth, and Harness IDP (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source Internal Developer Portals and service catalogs (`Backstage`, `Red Hat Developer Hub (RHDH)`, `Port-Ocean`, `KubeVela`, `kratix`, `DevLake`), service dependency & topology discovery (`OpenTelemetry Service Graph`, `Kiali`, `Pixie`, `Cartography`), and self-service scaffolding/scorecard engines (`Cookiecutter`, `Copier`, `Yeoman`) — ideal for platform engineers, DevOps architects, SREs, and engineering leaders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Service Catalog](https://datadoghq.com)**  
  Observability-driven service catalog automatically discovering microservices from APM traces and linking them to team ownership, SLOs, deployment history, and security posture.

- **[Cortex](https://cortex.io)**  
  Internal Developer Portal and service catalog featuring production readiness scorecards, automated initiative tracking, dependency maps, and self-service scaffolding.

- **[OpsLevel](https://opslevel.com)**  
  Developer portal and service catalog unifying microservice ownership, maturity rubrics, campaign tracking, and AI-assisted self-service developer actions.

- **[Port](https://getport.io)**  
  No-code/low-code Internal Developer Portal allowing platform teams to define custom software catalog blueprints, scorecards, self-service actions, and RBAC.

- **[Atlassian Compass](https://atlassian.com)**  
  Distributed architecture catalog tracking microservices, libraries, dependencies, health scorecards, and deployment events natively integrated with Jira and Bitbucket.

- **[Roadie](https://roadie.io)**  
  Managed SaaS Backstage platform delivering hosted Spotify Backstage with pre-built plugins, scorecards, TechDocs, and zero-maintenance upgrades.

- **[Configure8](https://configure8.io)**  
  Universal internal developer portal auto-discovering cloud resources, repositories, services, and ownership across AWS, GCP, Azure, and Kubernetes.

- **[Sleuth](https://sleuth.io)**  
  Deployment tracking and DORA metrics platform connecting code changes, feature flags, and observability health to individual services and teams.

- **[Harness Internal Developer Portal (IDP)](https://harness.io)**  
  Enterprise IDP built on Backstage integrating software catalog governance, self-service workflows, scorecards, and Harness CI/CD pipelines.

- **[PagerDuty Service Directory](https://pagerduty.com)**  
  Operational service catalog mapping technical microservices and business services to on-call escalation policies, dependencies, and incident response workflows.

## Open-Source GitHub Projects

- **[Backstage (`backstage/backstage`)](https://github.com)**  
  CNCF incubating Apache-2.0 open-source framework created by Spotify for building Internal Developer Portals with a YAML-driven Software Catalog, TechDocs, and Software Templates.

- **[Red Hat Developer Hub / Janus IDP (`janus-idp/backstage-showcase`)](https://github.com)**  
  Apache-2.0 enterprise-ready open-source Backstage distribution pre-packaged with Kubernetes, Argo CD, Keycloak, Tekton, and Quay plugins out of the box.

- **[Kratix (`syntasso/kratix`)](https://github.com)**  
  Apache-2.0 open-source framework for building composable Internal Developer Platforms on Kubernetes using declarative "Promises" for self-service infrastructure and services.

- **[KubeVela (`kubevela/kubevela`)](https://github.com)**  
  CNCF incubating Open Application Model (OAM) platform engine offering a self-service application catalog, trait composition, and multi-cluster delivery workflows.

- **[Apache DevLake (`apache/incubator-devlake`)](https://github.com)**  
  Apache-2.0 open-source engineering data platform ingesting GitHub, GitLab, Jira, Jenkins, and PagerDuty data to compute DORA metrics and service reliability scorecards.

- **[Kiali (`kiali/kiali`)](https://github.com)**  
  Apache-2.0 observability console and live service topology catalog for Istio service meshes visualizing microservice traffic graphs, health, and configuration validation.

- **[Pixie (`pixie-io/pixie`)](https://github.com)**  
  CNCF incubating eBPF-powered Kubernetes observability tool automatically generating real-time service maps, HTTP/gRPC latency metrics, and database dependency catalogs without code changes.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com)**  
  CNCF sandbox Apache-2.0 asset and service graph engine consolidating cloud infrastructure, repositories, IAM roles, and dependencies into Neo4j for ownership and risk mapping.

- **[Port Ocean (`port-labs/ocean`)](https://github.com)**  
  Apache-2.0 open-source extensible integration framework syncing real-time metadata from Kubernetes, AWS, GitHub, GitLab, Jira, and PagerDuty into software catalogs.

- **[Copier (`copier-org/copier`)](https://github.com)**  
  MIT-licensed Python library and CLI for rendering and continuously updating Golden Path project templates—widely paired with service catalogs for automated repo scaffolding.

- **[Cookiecutter (`cookiecutter/cookiecutter`)](https://github.com)**  
  BSD-3-Clause industry-standard cross-platform project templating CLI enabling platform teams to scaffold standardized microservices, CI pipelines, and `catalog-info.yaml` descriptors.

- **[AsyncAPI Studio & Generator (`asyncapi/studio`)](https://github.com)**  
  Apache-2.0 open-source specification and catalog tooling documenting event-driven microservices, Kafka topics, and message schemas alongside REST APIs.

- **[Swagger UI / Scalar (`scalar/scalar`)](https://github.com)**  
  MIT-licensed modern open-source OpenAPI documentation and interactive API catalog portal unifying REST endpoints across internal microservices.

- **[Microcks (`microcks/microcks`)](https://github.com)**  
  CNCF sandbox open-source API mocking and contract-testing platform turning OpenAPI, AsyncAPI, GraphQL, and gRPC specs into a searchable, testable service catalog.

- **[NetBox (`netbox-community/netbox`)](https://github.com)**  
  Apache-2.0 infrastructure resource modeling (IRM) source of truth tracking physical/virtual servers, IP networks, and underlying infrastructure dependencies for software catalogs.

- **[OpenTelemetry Collector & Service Graph Connector (`open-telemetry/opentelemetry-collector-contrib`)](https://github.com)**  
  Apache-2.0 telemetry pipeline automatically deriving real-time service-to-service call graphs and RED metrics from distributed traces.

- **[Score (`score-spec/spec`)](https://github.com)**  
  Apache-2.0 developer-centric workload specification allowing teams to define service dependencies, databases, and environment contracts consistently across local Docker and Kubernetes.

### Additional Strong Open-Source Options

- **[Backstage Roadie Plugins (`RoadieHQ/roadie-backstage-plugins`)](https://github.com)** for open-source Backstage integrations covering AWS, GitHub Insights, Jira, PagerDuty, Argo CD, and Datadog.
- **[Backstage Community Plugins (`backstage/community-plugins`)](https://github.com)** for the official monorepo of community-maintained plugins extending Backstage catalogs with Kubecost, SonarQube, Snyk, and Grafana.
- **[Humanitec / Kratix + Argo CD (`argoproj/argo-cd`)](https://github.com)** for pairing declarative GitOps application catalogs with self-service developer workflows.
- **[Gitea / Forgejo (`go-gitea/gitea`)](https://github.com)** for self-hosted Git repositories and Actions runners backing internal Backstage software templates and TechDocs.
- **[Steampipe (`turbot/steampipe`)](https://github.com)** for querying live cloud, GitHub, and Kubernetes service metadata via SQL to power custom production-readiness scorecards.

**Frameworks for building custom systems**: Combine **Backstage / Red Hat Developer Hub** (for the core software catalog & TechDocs) with **Copier / Cookiecutter** (for Golden Path repo scaffolding), **Kratix + Argo CD** (for self-service infrastructure), **Apache DevLake** (for DORA & engineering scorecards), and **OpenTelemetry Service Graph** (for automated dependency discovery) for a complete, open-source Internal Developer Portal.

## How to Contribute

1. Fork the repo.
