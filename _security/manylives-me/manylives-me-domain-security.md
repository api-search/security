---
api_specs:
- filename: manylives-me-buyers-api-openapi.yml
  format: yaml
  label: manylives-me Buyers API
  slug: manylives-me-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manylives-me/openapi/manylives-me-buyers-api-openapi.yml
- filename: manylives-me-discovery-api-openapi.yml
  format: yaml
  label: manylives-me Discovery API
  slug: manylives-me-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manylives-me/openapi/manylives-me-discovery-api-openapi.yml
- filename: manylives-me-members-api-openapi.yml
  format: yaml
  label: manylives-me Members API
  slug: manylives-me-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manylives-me/openapi/manylives-me-members-api-openapi.yml
- filename: manylives-me-paid-api-openapi.yml
  format: yaml
  label: manylives-me Paid API
  slug: manylives-me-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manylives-me/openapi/manylives-me-paid-api-openapi.yml
- filename: manylives-me-sellers-api-openapi.yml
  format: yaml
  label: manylives-me Sellers API
  slug: manylives-me-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manylives-me/openapi/manylives-me-sellers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: manylives.me
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: manylives.me
  https: false
  https_record:
    present: false
- host: api.manylives.me
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: manylives-me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for manylives-me, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: manylives-me
provider_slug: manylives-me
slug: manylives-me-domain-security
source_filename: manylives-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: manylives.me\n  https_record:\n    present: false\n  https: false\n- host: api.manylives.me\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: manylives.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manylives-me/security/manylives-me-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Artificial Intelligence
- Payments
- Cryptocurrency
- Tools
---
