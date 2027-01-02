---
api_specs:
- filename: ollynk-io-catalog-api-openapi.yml
  format: yaml
  label: Ollynk Catalog API
  slug: ollynk-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollynk-io/openapi/ollynk-io-catalog-api-openapi.yml
- filename: ollynk-io-crm-api-openapi.yml
  format: yaml
  label: Ollynk CRM API
  slug: ollynk-io-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollynk-io/openapi/ollynk-io-crm-api-openapi.yml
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
  domain: ollynk.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 12 04:24:33 2027 GMT
  host: ollynk.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ollynk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ollynk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ollynk
provider_slug: ollynk-io
slug: ollynk-io-domain-security
source_filename: ollynk-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ollynk.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 04:24:33 2027 GMT\n  hsts: false\ndomains:\n- domain: ollynk.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ollynk-io/security/ollynk-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fitness
- Wellness
- Booking
- Scheduling
- Membership
- Studio Management
- MCP
- Latin America
- Mexico
---
