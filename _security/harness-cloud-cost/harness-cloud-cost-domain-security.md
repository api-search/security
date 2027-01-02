---
api_specs:
- filename: harness-cloud-cost-anomalies-api-openapi.yml
  format: yaml
  label: Harness Cloud Cost Management Anomalies API
  slug: harness-cloud-cost-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harness-cloud-cost/openapi/harness-cloud-cost-anomalies-api-openapi.yml
- filename: harness-cloud-cost-budgets-api-openapi.yml
  format: yaml
  label: Harness Cloud Cost Management Budgets API
  slug: harness-cloud-cost-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harness-cloud-cost/openapi/harness-cloud-cost-budgets-api-openapi.yml
- filename: harness-cloud-cost-connectors-api-openapi.yml
  format: yaml
  label: Harness Cloud Cost Management Connectors API
  slug: harness-cloud-cost-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harness-cloud-cost/openapi/harness-cloud-cost-connectors-api-openapi.yml
- filename: harness-cloud-cost-cost-categories-api-openapi.yml
  format: yaml
  label: Harness Cloud Cost Management Cost Categories API
  slug: harness-cloud-cost-cost-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harness-cloud-cost/openapi/harness-cloud-cost-cost-categories-api-openapi.yml
- filename: harness-cloud-cost-perspectives-api-openapi.yml
  format: yaml
  label: Harness Cloud Cost Management Perspectives API
  slug: harness-cloud-cost-perspectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harness-cloud-cost/openapi/harness-cloud-cost-perspectives-api-openapi.yml
- filename: harness-cloud-cost-recommendations-api-openapi.yml
  format: yaml
  label: Harness Cloud Cost Management Recommendations API
  slug: harness-cloud-cost-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harness-cloud-cost/openapi/harness-cloud-cost-recommendations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: harness.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - slack
  - stripe
  - twilio
  - zoom
hosts:
- cert_expires: Feb 15 23:59:59 2027 GMT
  host: www.harness.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: app.harness.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Harness Cloud Cost Management Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Harness Cloud Cost Management, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Harness Cloud Cost Management
provider_slug: harness-cloud-cost
slug: harness-cloud-cost-domain-security
source_filename: harness-cloud-cost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.harness.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.harness.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: harness.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  - stripe\n  - twilio\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/harness-cloud-cost/security/harness-cloud-cost-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Anomaly Detection
- Budgets
- Cloud Cost Management
- FinOps
- Kubernetes
- Recommendations
---
