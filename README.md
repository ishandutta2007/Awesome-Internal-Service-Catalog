![Awesome Internal Service Catalog](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Internal-Service-Catalog

## Top Internal Service Catalog Ecosystem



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



## 📊 Sector Overview & Market Dynamics

The Internal Developer Portal (IDP) and Internal Service Catalog market is valued between **$2.85 billion** (focused IDP) and **$8.87 billion** (broader platform engineering) in 2025–2026, growing at ~21–24% CAGR. The sector is **moderately fragmented** rather than winner-take-all: while Spotify's open-source Backstage anchors mindshare, a wide range of specialized commercial SaaS vendors (Datadog, Atlassian, Harness, Port, Cortex, OpsLevel) and custom in-house builds compete across catalogs, scorecards, and golden paths.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog Service Catalog](https://datadoghq.com)** | Observability-driven service catalog automatically discovering microservices from APM traces and linking them to team ownership, SLOs, deployment history, and security posture. | Starts at **$15/host/month** (Infrastructure Pro, billed annually; APM adds **$31+/host/month**) | **Free Forever:** Up to **5 hosts**, unlimited users, 1,000+ integrations, **1-day metric retention** (no APM); **14-day free trial** for paid Pro/Enterprise tiers | **~$62B–$72B** market cap ($4.28B TTM revenue) |
| **[Atlassian Compass](https://atlassian.com)** | Distributed architecture catalog tracking microservices, libraries, dependencies, health scorecards, and deployment events natively integrated with Jira and Bitbucket. | Starts at **$7.67–$7.75/full user/month** (Standard Plan) | **Free Forever:** Up to **3 full (billable) users** + unlimited basic/view-only users; **14-day free trial** for Standard/Premium tiers | **~$31B** market cap ($6.91B TTM revenue) |
| **[Harness Internal Developer Portal (IDP)](https://harness.io)** | Enterprise IDP built on Backstage integrating software catalog governance, self-service workflows, scorecards, and Harness CI/CD pipelines. | Starts at **$0.75/HSU** (Harness Subscription Units, Essentials tier) | **Free Forever:** **1,000–2,000 free monthly credits/HSUs** for individuals and small teams; **14-day free trial** for paid tiers | **$5.5B** valuation ($250M+ ARR) |
| **[Port](https://getport.io)** | No-code/low-code Internal Developer Portal allowing platform teams to define custom software catalog blueprints, scorecards, self-service actions, and RBAC. | Starts at **$30/seat/month** (Basic Plan, billed annually, up to 50 devs) | **Free Forever:** Up to **5 seats**, **10,000 entities**, community support, and limited AI agents (no time limit) | **$800M** valuation (~$160M total funding) |
| **[Cortex](https://cortex.io)** | Internal Developer Portal and service catalog featuring production readiness scorecards, automated initiative tracking, dependency maps, and self-service scaffolding. | Starts at **~$39,000/year** (~50 users on AWS Marketplace; mid-market ACV $30k–$90k+) | **Free Trial Only:** Sales-led **POC / guided trial** via sales or AWS/Azure Marketplace (no permanent free tier) | **$470M** valuation (~$27M est. ARR) |
| **[OpsLevel](https://opslevel.com)** | Developer portal and service catalog unifying microservice ownership, maturity rubrics, campaign tracking, and AI-assisted self-service developer actions. | Starts at **~$39/dev/month** (AWS Marketplace; ~$350–$600/dev/year, median ~$28,800/year) | **Free Trial Only:** **14-day to 30-day free trial** / guided POC for qualified buyers via sales | **~$60M** est. valuation ($20M–$22.2M total funding) |
| **[Sleuth](https://sleuth.io)** | Deployment tracking and DORA metrics platform connecting code changes, feature flags, and observability health to individual services and teams. | Custom enterprise pricing (SaaS or self-hosted for DORA & Skills Enterprise) | **Free Forever (OSS):** **SX** open-source self-hosted tier (Apache 2.0); **custom sales-led trial** for DORA/Enterprise | **~$44M** est. valuation ($3.4M–$4.9M est. ARR) |
| **[Configure8](https://configure8.io)** | Universal internal developer portal auto-discovering cloud resources, repositories, services, and ownership across AWS, GCP, Azure, and Kubernetes. | Starts at **$19/user/month** | **Free Forever:** Free plan for small teams, startups, and nonprofits + **free trial** for paid features | **~$14M–$36M** est. valuation ($1.5M–$3.4M est. ARR) |
| **[Roadie](https://roadie.io)** | Managed SaaS Backstage platform delivering hosted Spotify Backstage with pre-built plugins, scorecards, TechDocs, and zero-maintenance upgrades. | Starts at **$24/developer/month** (Teams Plan, ~50–150 devs, unlimited entities) | **Free Trial Only:** Managed **free trial** to evaluate hosted Backstage (no permanent free tier) | **$2.8M+** seed funding (private; ARR/valuation undisclosed) |



- **[PagerDuty Service Directory](https://pagerduty.com)**  

  Operational service catalog mapping technical microservices and business services to on-call escalation policies, dependencies, and incident response workflows.



## 🛠️ Open-Source GitHub Projects

- **[Gitea (`go-gitea/gitea`)](https://github.com/go-gitea/gitea)** [![GitHub_Stars](https://img.shields.io/github/stars/go-gitea/gitea?style=social&color=white)](https://github.com/go-gitea/gitea/stargazers)  
  Self-hosted Git repositories and Actions runners backing internal Backstage software templates and TechDocs.

- **[Backstage (`backstage/backstage`)](https://github.com/backstage/backstage)** [![GitHub_Stars](https://img.shields.io/github/stars/backstage/backstage?style=social&color=white)](https://github.com/backstage/backstage/stargazers)  
  CNCF incubating Apache-2.0 open-source framework created by Spotify for building Internal Developer Portals with a YAML-driven Software Catalog, TechDocs, and Software Templates.

- **[Cookiecutter (`cookiecutter/cookiecutter`)](https://github.com/cookiecutter/cookiecutter)** [![GitHub_Stars](https://img.shields.io/github/stars/cookiecutter/cookiecutter?style=social&color=white)](https://github.com/cookiecutter/cookiecutter/stargazers)  
  BSD-3-Clause industry-standard cross-platform project templating CLI enabling platform teams to scaffold standardized microservices, CI pipelines, and `catalog-info.yaml` descriptors.

- **[Argo CD (`argoproj/argo-cd`)](https://github.com/argoproj/argo-cd)** [![GitHub_Stars](https://img.shields.io/github/stars/argoproj/argo-cd?style=social&color=white)](https://github.com/argoproj/argo-cd/stargazers)  
  Declarative GitOps continuous delivery tool for Kubernetes, frequently paired with developer portals for self-service application catalogs and deployment workflows.

- **[NetBox (`netbox-community/netbox`)](https://github.com/netbox-community/netbox)** [![GitHub_Stars](https://img.shields.io/github/stars/netbox-community/netbox?style=social&color=white)](https://github.com/netbox-community/netbox/stargazers)  
  Apache-2.0 infrastructure resource modeling (IRM) source of truth tracking physical/virtual servers, IP networks, and underlying infrastructure dependencies for software catalogs.

- **[Crossplane (`crossplane/crossplane`)](https://github.com/crossplane/crossplane)** [![GitHub_Stars](https://img.shields.io/github/stars/crossplane/crossplane?style=social&color=white)](https://github.com/crossplane/crossplane/stargazers)  
  CNCF graduated open-source control plane enabling platform teams to build self-service infrastructure APIs and Golden Path compositions on Kubernetes.

- **[Coder (`coder/coder`)](https://github.com/coder/coder)** [![GitHub_Stars](https://img.shields.io/github/stars/coder/coder?style=social&color=white)](https://github.com/coder/coder/stargazers)  
  Open-source cloud development environment (CDE) platform providing self-service, Terraform-defined workspaces that integrate into internal developer portals.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Zero-ETL SQL engine for querying live cloud, GitHub, and Kubernetes service metadata to power custom production-readiness scorecards.

- **[KubeVela (`kubevela/kubevela`)](https://github.com/kubevela/kubevela)** [![GitHub_Stars](https://img.shields.io/github/stars/kubevela/kubevela?style=social&color=white)](https://github.com/kubevela/kubevela/stargazers)  
  CNCF incubating Open Application Model (OAM) platform engine offering a self-service application catalog, trait composition, and multi-cluster delivery workflows.

- **[Pixie (`pixie-io/pixie`)](https://github.com/pixie-io/pixie)** [![GitHub_Stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers)  
  CNCF incubating eBPF-powered Kubernetes observability tool automatically generating real-time service maps, HTTP/gRPC latency metrics, and database dependency catalogs without code changes.

- **[OpenTelemetry Collector Contrib (`open-telemetry/opentelemetry-collector-contrib`)](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  Apache-2.0 telemetry pipeline automatically deriving real-time service-to-service call graphs and RED metrics from distributed traces.

- **[Kiali (`kiali/kiali`)](https://github.com/kiali/kiali)** [![GitHub_Stars](https://img.shields.io/github/stars/kiali/kiali?style=social&color=white)](https://github.com/kiali/kiali/stargazers)  
  Apache-2.0 observability console and live service topology catalog for Istio service meshes visualizing microservice traffic graphs, health, and configuration validation.

- **[Apache DevLake (`apache/incubator-devlake`)](https://github.com/apache/incubator-devlake)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/incubator-devlake?style=social&color=white)](https://github.com/apache/incubator-devlake/stargazers)  
  Apache-2.0 open-source engineering data platform ingesting GitHub, GitLab, Jira, Jenkins, and PagerDuty data to compute DORA metrics and service reliability scorecards.

- **[Scalar (`scalar/scalar`)](https://github.com/scalar/scalar)** [![GitHub_Stars](https://img.shields.io/github/stars/scalar/scalar?style=social&color=white)](https://github.com/scalar/scalar/stargazers)  
  MIT-licensed modern open-source OpenAPI documentation and interactive API catalog portal unifying REST endpoints across internal microservices.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com/cartography-cncf/cartography)** [![GitHub_Stars](https://img.shields.io/github/stars/cartography-cncf/cartography?style=social&color=white)](https://github.com/cartography-cncf/cartography/stargazers)  
  CNCF sandbox Apache-2.0 asset and service graph engine consolidating cloud infrastructure, repositories, IAM roles, and dependencies into Neo4j for ownership and risk mapping.

- **[Copier (`copier-org/copier`)](https://github.com/copier-org/copier)** [![GitHub_Stars](https://img.shields.io/github/stars/copier-org/copier?style=social&color=white)](https://github.com/copier-org/copier/stargazers)  
  MIT-licensed Python library and CLI for rendering and continuously updating Golden Path project templates—widely paired with service catalogs for automated repo scaffolding.

- **[Keptn (`keptn/keptn`)](https://github.com/keptn/keptn)** [![GitHub_Stars](https://img.shields.io/github/stars/keptn/keptn?style=social&color=white)](https://github.com/keptn/keptn/stargazers)  
  CNCF incubating cloud-native application lifecycle orchestration tool providing SLO-driven quality gates, DORA metrics, and deployment observability.

- **[Microcks (`microcks/microcks`)](https://github.com/microcks/microcks)** [![GitHub_Stars](https://img.shields.io/github/stars/microcks/microcks?style=social&color=white)](https://github.com/microcks/microcks/stargazers)  
  CNCF sandbox open-source API mocking and contract-testing platform turning OpenAPI, AsyncAPI, GraphQL, and gRPC specs into a searchable, testable service catalog.

- **[AsyncAPI Studio (`asyncapi/studio`)](https://github.com/asyncapi/studio)** [![GitHub_Stars](https://img.shields.io/github/stars/asyncapi/studio?style=social&color=white)](https://github.com/asyncapi/studio/stargazers)  
  Apache-2.0 open-source specification and catalog tooling documenting event-driven microservices, Kafka topics, and message schemas alongside REST APIs.

- **[Kratix (`syntasso/kratix`)](https://github.com/syntasso/kratix)** [![GitHub_Stars](https://img.shields.io/github/stars/syntasso/kratix?style=social&color=white)](https://github.com/syntasso/kratix/stargazers)  
  Apache-2.0 open-source framework for building composable Internal Developer Platforms on Kubernetes using declarative "Promises" for self-service infrastructure and services.

- **[Backstage Community Plugins (`backstage/community-plugins`)](https://github.com/backstage/community-plugins)** [![GitHub_Stars](https://img.shields.io/github/stars/backstage/community-plugins?style=social&color=white)](https://github.com/backstage/community-plugins/stargazers)  
  Official monorepo of community-maintained plugins extending Backstage catalogs with Kubecost, SonarQube, Snyk, and Grafana.

- **[Port Ocean (`port-labs/ocean`)](https://github.com/port-labs/ocean)** [![GitHub_Stars](https://img.shields.io/github/stars/port-labs/ocean?style=social&color=white)](https://github.com/port-labs/ocean/stargazers)  
  Apache-2.0 open-source extensible integration framework syncing real-time metadata from Kubernetes, AWS, GitHub, GitLab, Jira, and PagerDuty into software catalogs.

- **[Score (`score-spec/spec`)](https://github.com/score-spec/spec)** [![GitHub_Stars](https://img.shields.io/github/stars/score-spec/spec?style=social&color=white)](https://github.com/score-spec/spec/stargazers)  
  Apache-2.0 developer-centric workload specification allowing teams to define service dependencies, databases, and environment contracts consistently across local Docker and Kubernetes.

- **[Red Hat Developer Hub / Janus IDP (`janus-idp/backstage-showcase`)](https://github.com/janus-idp/backstage-showcase)** [![GitHub_Stars](https://img.shields.io/github/stars/janus-idp/backstage-showcase?style=social&color=white)](https://github.com/janus-idp/backstage-showcase/stargazers)  
  Apache-2.0 enterprise-ready open-source Backstage distribution pre-packaged with Kubernetes, Argo CD, Keycloak, Tekton, and Quay plugins out of the box.

- **[Backstage Roadie Plugins (`RoadieHQ/roadie-backstage-plugins`)](https://github.com/RoadieHQ/roadie-backstage-plugins)** [![GitHub_Stars](https://img.shields.io/github/stars/RoadieHQ/roadie-backstage-plugins?style=social&color=white)](https://github.com/RoadieHQ/roadie-backstage-plugins/stargazers)  
  Open-source Backstage integrations covering AWS, GitHub Insights, Jira, PagerDuty, Argo CD, and Datadog.



**Frameworks for building custom systems**: Combine **Backstage / Red Hat Developer Hub** (for the core software catalog & TechDocs) with **Copier / Cookiecutter** (for Golden Path repo scaffolding), **Kratix + Argo CD** (for self-service infrastructure), **Apache DevLake** (for DORA & engineering scorecards), and **OpenTelemetry Service Graph** (for automated dependency discovery) for a complete, open-source Internal Developer Portal.



## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Internal-Service-Catalog&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Internal-Service-Catalog&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Internal-Service-Catalog&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Internal-Service-Catalog&type=date&legend=top-left)

## 🤝 How to Contribute



1. Fork the repo.

## 💖 Support

Thank you for checking out **Awesome-Internal-Service-Catalog**! If you find this list helpful, please consider giving it a ⭐ **star**, **forking** it, and **sharing** it with your team or community.

If you'd like to support the maintenance of this project, you can buy me a coffee via the [Sponsor Dashboard](https://github.com/sponsoss/ishandutta2007). ☕

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Internal-Service-Catalog&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Internal-Service-Catalog_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Internal-Service-Catalog_growth.svg">
  </picture>
</a>
