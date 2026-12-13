---
api_specs:
- filename: cast-ai-ai-enabler-api-openapi.yml
  format: yaml
  label: CAST AI AI Enabler API
  slug: cast-ai-ai-enabler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-ai-enabler-api-openapi.yml
- filename: cast-ai-allocation-groups-api-openapi.yml
  format: yaml
  label: CAST AI Allocation Groups API
  slug: cast-ai-allocation-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-allocation-groups-api-openapi.yml
- filename: cast-ai-autoscaler-api-openapi.yml
  format: yaml
  label: CAST AI Autoscaler API
  slug: cast-ai-autoscaler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-autoscaler-api-openapi.yml
- filename: cast-ai-cluster-actions-api-openapi.yml
  format: yaml
  label: CAST AI Cluster Actions API
  slug: cast-ai-cluster-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-cluster-actions-api-openapi.yml
- filename: cast-ai-cost-reports-api-openapi.yml
  format: yaml
  label: CAST AI Cost Reports API
  slug: cast-ai-cost-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-cost-reports-api-openapi.yml
- filename: cast-ai-external-clusters-api-openapi.yml
  format: yaml
  label: CAST AI External Clusters API
  slug: cast-ai-external-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-external-clusters-api-openapi.yml
- filename: cast-ai-hibernation-schedules-api-openapi.yml
  format: yaml
  label: CAST AI Hibernation Schedules API
  slug: cast-ai-hibernation-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-hibernation-schedules-api-openapi.yml
- filename: cast-ai-insights-api-openapi.yml
  format: yaml
  label: CAST AI Insights API
  slug: cast-ai-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-insights-api-openapi.yml
- filename: cast-ai-inventory-api-openapi.yml
  format: yaml
  label: CAST AI Inventory API
  slug: cast-ai-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-inventory-api-openapi.yml
- filename: cast-ai-node-configuration-api-openapi.yml
  format: yaml
  label: CAST AI Node Configuration API
  slug: cast-ai-node-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-node-configuration-api-openapi.yml
- filename: cast-ai-node-templates-api-openapi.yml
  format: yaml
  label: CAST AI Node Templates API
  slug: cast-ai-node-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-node-templates-api-openapi.yml
- filename: cast-ai-operations-api-openapi.yml
  format: yaml
  label: CAST AI Operations API
  slug: cast-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-operations-api-openapi.yml
- filename: cast-ai-policies-api-openapi.yml
  format: yaml
  label: CAST AI Policies API
  slug: cast-ai-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-policies-api-openapi.yml
- filename: cast-ai-pricing-api-openapi.yml
  format: yaml
  label: CAST AI Pricing API
  slug: cast-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-pricing-api-openapi.yml
- filename: cast-ai-scheduled-rebalancing-api-openapi.yml
  format: yaml
  label: CAST AI Scheduled Rebalancing API
  slug: cast-ai-scheduled-rebalancing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-scheduled-rebalancing-api-openapi.yml
- filename: cast-ai-settings-api-openapi.yml
  format: yaml
  label: CAST AI Settings API
  slug: cast-ai-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-settings-api-openapi.yml
- filename: cast-ai-workload-optimization-api-openapi.yml
  format: yaml
  label: CAST AI Workload Optimization API
  slug: cast-ai-workload-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cast-ai/openapi/cast-ai-workload-optimization-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: true
  domain: cast.ai
  spf: true
hosts:
- cert_expires: Mar  4 15:48:41 2027 GMT
  host: cast.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 25 02:48:26 2027 GMT
  host: docs.cast.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  2 08:42:25 2027 GMT
  host: api.cast.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CAST AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CAST AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: CAST AI
provider_slug: cast-ai
slug: cast-ai-domain-security
source_filename: cast-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cast.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 15:48:41 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.cast.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 02:48:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cast.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 08:42:25 2027 GMT\n  hsts: null\ndomains:\n- domain: cast.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cast-ai/security/cast-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Auto-Scaling
- Cloud Infrastructure
- Cost Optimization
- DevOps
- FinOps
- Kubernetes
- Observability
---
