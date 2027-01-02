---
api_specs:
- filename: nory-authorization-api-openapi.yml
  format: yaml
  label: Nory Authorization API
  slug: nory-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nory/openapi/nory-authorization-api-openapi.yml
- filename: nory-branch-api-openapi.yml
  format: yaml
  label: Nory Branch API
  slug: nory-branch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nory/openapi/nory-branch-api-openapi.yml
- filename: nory-brands-api-openapi.yml
  format: yaml
  label: Nory Brands API
  slug: nory-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nory/openapi/nory-brands-api-openapi.yml
- filename: nory-employee-punch-api-openapi.yml
  format: yaml
  label: Nory Employee Punch API
  slug: nory-employee-punch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nory/openapi/nory-employee-punch-api-openapi.yml
- filename: nory-integration-api-openapi.yml
  format: yaml
  label: Nory Integration API
  slug: nory-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nory/openapi/nory-integration-api-openapi.yml
- filename: nory-inventory-api-openapi.yml
  format: yaml
  label: Nory Inventory API
  slug: nory-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nory/openapi/nory-inventory-api-openapi.yml
- filename: nory-inventory-orders-api-openapi.yml
  format: yaml
  label: Nory Inventory Orders API
  slug: nory-inventory-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nory/openapi/nory-inventory-orders-api-openapi.yml
- filename: nory-location-settings-api-openapi.yml
  format: yaml
  label: Nory Location Settings API
  slug: nory-location-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nory/openapi/nory-location-settings-api-openapi.yml
- filename: nory-refresh-token-api-openapi.yml
  format: yaml
  label: Nory Refresh token API
  slug: nory-refresh-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nory/openapi/nory-refresh-token-api-openapi.yml
- filename: nory-templates-api-openapi.yml
  format: yaml
  label: Nory Templates API
  slug: nory-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nory/openapi/nory-templates-api-openapi.yml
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
  domain: nory.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar  9 17:53:44 2027 GMT
  host: nory.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: sandbox.nory.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nory, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nory
provider_slug: nory
slug: nory-domain-security
source_filename: nory-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nory.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:53:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sandbox.nory.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: nory.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nory/security/nory-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Restaurant
- Hospitality
- Inventory
- Workforce
- Payroll
- Point-of-Sale
- Artificial Intelligence
- Food and Beverage
---
