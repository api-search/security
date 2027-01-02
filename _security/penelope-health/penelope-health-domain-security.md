---
api_specs:
- filename: penelope-health-health-checks-api-openapi.yml
  format: yaml
  label: Penelope Health Health checks API
  slug: penelope-health-health-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-health-checks-api-openapi.yml
- filename: penelope-health-insurance-plans-api-openapi.yml
  format: yaml
  label: Penelope Health Insurance plans API
  slug: penelope-health-insurance-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-insurance-plans-api-openapi.yml
- filename: penelope-health-policies-api-openapi.yml
  format: yaml
  label: Penelope Health Policies API
  slug: penelope-health-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-policies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: penelope.health
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 18 15:44:55 2027 GMT
  host: penelope.health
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
name: Penelope Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Penelope Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Penelope Health
provider_slug: penelope-health
slug: penelope-health-domain-security
source_filename: penelope-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: penelope.health\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 15:44:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: penelope.health\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/penelope-health/security/penelope-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Health Insurance
- Payer Policies
- Prior Authorization
- Medical Coverage
- Revenue Cycle Management
- MCP
---
