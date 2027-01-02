---
api_specs:
- filename: ternary-anomaly-detection-api-openapi.yml
  format: yaml
  label: Ternary Anomaly Detection API
  slug: ternary-anomaly-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ternary/openapi/ternary-anomaly-detection-api-openapi.yml
- filename: ternary-commitments-api-openapi.yml
  format: yaml
  label: Ternary Commitments API
  slug: ternary-commitments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ternary/openapi/ternary-commitments-api-openapi.yml
- filename: ternary-cost-allocation-api-openapi.yml
  format: yaml
  label: Ternary Cost Allocation API
  slug: ternary-cost-allocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ternary/openapi/ternary-cost-allocation-api-openapi.yml
- filename: ternary-forecasting-api-openapi.yml
  format: yaml
  label: Ternary Forecasting API
  slug: ternary-forecasting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ternary/openapi/ternary-forecasting-api-openapi.yml
- filename: ternary-kubernetes-api-openapi.yml
  format: yaml
  label: Ternary Kubernetes API
  slug: ternary-kubernetes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ternary/openapi/ternary-kubernetes-api-openapi.yml
- filename: ternary-reporting-api-openapi.yml
  format: yaml
  label: Ternary Reporting API
  slug: ternary-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ternary/openapi/ternary-reporting-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ternary.app
  mta_sts: false
  mx: 5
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
  - openai
hosts:
- cert_expires: Feb 13 22:30:51 2027 GMT
  host: ternary.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 22:05:07 2027 GMT
  host: api.ternary.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ternary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ternary, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ternary
provider_slug: ternary
slug: ternary-domain-security
source_filename: ternary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ternary.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:30:51 2027 GMT\n  hsts: false\n- host: api.ternary.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 22:05:07 2027 GMT\n  hsts: null\ndomains:\n- domain: ternary.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ternary/security/ternary-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud Cost Management
- Cost Optimization
- FinOps
- Google Cloud
- Kubernetes
- Multi-Cloud
---
