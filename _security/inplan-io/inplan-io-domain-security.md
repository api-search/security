---
api_specs:
- filename: inplan-io-check-api-openapi.yml
  format: yaml
  label: InPlan Check API
  slug: inplan-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-check-api-openapi.yml
- filename: inplan-io-coverage-api-openapi.yml
  format: yaml
  label: InPlan Coverage API
  slug: inplan-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-coverage-api-openapi.yml
- filename: inplan-io-plans-api-openapi.yml
  format: yaml
  label: InPlan Plans API
  slug: inplan-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-plans-api-openapi.yml
- filename: inplan-io-providers-api-openapi.yml
  format: yaml
  label: InPlan Providers API
  slug: inplan-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-providers-api-openapi.yml
- filename: inplan-io-status-api-openapi.yml
  format: yaml
  label: InPlan Status API
  slug: inplan-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inplan.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 03:43:57 2027 GMT
  host: inplan.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: InPlan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InPlan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: InPlan
provider_slug: inplan-io
slug: inplan-io-domain-security
source_filename: inplan-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inplan.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:43:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: inplan.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inplan-io/security/inplan-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Health Insurance
- Provider Networks
- Health Plans
- Medicare Advantage
- NPI
- MCP
---
