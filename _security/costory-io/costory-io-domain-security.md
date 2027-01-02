---
api_specs:
- filename: costory-io-access-api-openapi.yml
  format: yaml
  label: Costory Access API
  slug: costory-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-access-api-openapi.yml
- filename: costory-io-admin-api-openapi.yml
  format: yaml
  label: Costory Admin API
  slug: costory-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-admin-api-openapi.yml
- filename: costory-io-admin-billing-datasources-api-openapi.yml
  format: yaml
  label: Costory Admin Billing Datasources API
  slug: costory-io-admin-billing-datasources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-admin-billing-datasources-api-openapi.yml
- filename: costory-io-admin-teams-api-openapi.yml
  format: yaml
  label: Costory Admin Teams API
  slug: costory-io-admin-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-admin-teams-api-openapi.yml
- filename: costory-io-alerts-v2-api-openapi.yml
  format: yaml
  label: Costory Alerts V2 API
  slug: costory-io-alerts-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-alerts-v2-api-openapi.yml
- filename: costory-io-budgets-api-openapi.yml
  format: yaml
  label: Costory Budgets API
  slug: costory-io-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-budgets-api-openapi.yml
- filename: costory-io-custom-metrics-api-openapi.yml
  format: yaml
  label: Costory Custom Metrics API
  slug: costory-io-custom-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-custom-metrics-api-openapi.yml
- filename: costory-io-dashboards-api-openapi.yml
  format: yaml
  label: Costory Dashboards API
  slug: costory-io-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-dashboards-api-openapi.yml
- filename: costory-io-dimensions-api-openapi.yml
  format: yaml
  label: Costory Dimensions API
  slug: costory-io-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-dimensions-api-openapi.yml
- filename: costory-io-enrichments-api-openapi.yml
  format: yaml
  label: Costory Enrichments API
  slug: costory-io-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-enrichments-api-openapi.yml
- filename: costory-io-events-api-openapi.yml
  format: yaml
  label: Costory Events API
  slug: costory-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-events-api-openapi.yml
- filename: costory-io-metrics-api-openapi.yml
  format: yaml
  label: Costory Metrics API
  slug: costory-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-metrics-api-openapi.yml
- filename: costory-io-query-costs-api-openapi.yml
  format: yaml
  label: Costory Query Costs API
  slug: costory-io-query-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-query-costs-api-openapi.yml
- filename: costory-io-reports-api-openapi.yml
  format: yaml
  label: Costory Reports API
  slug: costory-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-reports-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: costory.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 15:52:59 2027 GMT
  host: costory.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Costory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Costory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Costory
provider_slug: costory-io
slug: costory-io-domain-security
source_filename: costory-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: costory.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 15:52:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: costory.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/costory-io/security/costory-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- FinOps
- Cloud Cost Management
- Cost Allocation
- MCP
- Budgets
- Alerts
- Kubernetes
- LLM Cost
---
