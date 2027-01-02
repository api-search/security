---
api_specs:
- filename: cosmo-tech-dataset-api-openapi.yml
  format: yaml
  label: Cosmo Tech Dataset API
  slug: cosmo-tech-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmo-tech/openapi/cosmo-tech-dataset-api-openapi.yml
- filename: cosmo-tech-meta-api-openapi.yml
  format: yaml
  label: Cosmo Tech Meta API
  slug: cosmo-tech-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmo-tech/openapi/cosmo-tech-meta-api-openapi.yml
- filename: cosmo-tech-organization-api-openapi.yml
  format: yaml
  label: Cosmo Tech Organization API
  slug: cosmo-tech-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmo-tech/openapi/cosmo-tech-organization-api-openapi.yml
- filename: cosmo-tech-run-api-openapi.yml
  format: yaml
  label: Cosmo Tech Run API
  slug: cosmo-tech-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmo-tech/openapi/cosmo-tech-run-api-openapi.yml
- filename: cosmo-tech-runner-api-openapi.yml
  format: yaml
  label: Cosmo Tech Runner API
  slug: cosmo-tech-runner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmo-tech/openapi/cosmo-tech-runner-api-openapi.yml
- filename: cosmo-tech-solution-api-openapi.yml
  format: yaml
  label: Cosmo Tech Solution API
  slug: cosmo-tech-solution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmo-tech/openapi/cosmo-tech-solution-api-openapi.yml
- filename: cosmo-tech-workspace-api-openapi.yml
  format: yaml
  label: Cosmo Tech Workspace API
  slug: cosmo-tech-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosmo-tech/openapi/cosmo-tech-workspace-api-openapi.yml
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
  domain: cosmotech.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 22 22:58:20 2027 GMT
  host: cosmotech.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: dev.api.cosmotech.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cosmo Tech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cosmo Tech, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cosmo Tech
provider_slug: cosmo-tech
slug: cosmo-tech-domain-security
source_filename: cosmo-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cosmotech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 22:58:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.api.cosmotech.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cosmotech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cosmo-tech/security/cosmo-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Simulation
- Digital Twin
- Artificial Intelligence
- Supply Chain
- Predictive Analytics
- Industrial
---
