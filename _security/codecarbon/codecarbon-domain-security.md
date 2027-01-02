---
api_specs:
- filename: codecarbon-auth-api-openapi.yml
  format: yaml
  label: CodeCarbon Auth API
  slug: codecarbon-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-auth-api-openapi.yml
- filename: codecarbon-codecarbon-api-api-openapi.yml
  format: yaml
  label: CodeCarbon CodeCarbon API
  slug: codecarbon-codecarbon-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-codecarbon-api-api-openapi.yml
- filename: codecarbon-emissions-api-openapi.yml
  format: yaml
  label: CodeCarbon Emissions API
  slug: codecarbon-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-emissions-api-openapi.yml
- filename: codecarbon-experiments-api-openapi.yml
  format: yaml
  label: CodeCarbon Experiments API
  slug: codecarbon-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-experiments-api-openapi.yml
- filename: codecarbon-fastapi-api-openapi.yml
  format: yaml
  label: CodeCarbon Fast API
  slug: codecarbon-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-fastapi-api-openapi.yml
- filename: codecarbon-organizations-api-openapi.yml
  format: yaml
  label: CodeCarbon Organizations API
  slug: codecarbon-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-organizations-api-openapi.yml
- filename: codecarbon-project-tokens-api-openapi.yml
  format: yaml
  label: CodeCarbon Project tokens API
  slug: codecarbon-project-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-project-tokens-api-openapi.yml
- filename: codecarbon-projects-api-openapi.yml
  format: yaml
  label: CodeCarbon Projects API
  slug: codecarbon-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-projects-api-openapi.yml
- filename: codecarbon-runs-api-openapi.yml
  format: yaml
  label: CodeCarbon Runs API
  slug: codecarbon-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-runs-api-openapi.yml
- filename: codecarbon-telemetry-api-openapi.yml
  format: yaml
  label: CodeCarbon Telemetry API
  slug: codecarbon-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-telemetry-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: codecarbon.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 23 01:02:51 2027 GMT
  host: codecarbon.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 13:35:49 2027 GMT
  host: docs.codecarbon.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 18:21:16 2027 GMT
  host: api.codecarbon.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CodeCarbon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CodeCarbon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CodeCarbon
provider_slug: codecarbon
slug: codecarbon-domain-security
source_filename: codecarbon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codecarbon.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 01:02:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: docs.codecarbon.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 13:35:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.codecarbon.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 18:21:16 2027 GMT\n  hsts: null\ndomains:\n- domain: codecarbon.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codecarbon/security/codecarbon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Carbon Emissions
- Sustainability
- Machine Learning
- Open Source
- Python
- Green Software
---
