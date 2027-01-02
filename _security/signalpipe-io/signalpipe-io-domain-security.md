---
api_specs:
- filename: signalpipe-io-actions-api-openapi.yml
  format: yaml
  label: SignalPipe Actions API
  slug: signalpipe-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-actions-api-openapi.yml
- filename: signalpipe-io-companion-api-openapi.yml
  format: yaml
  label: SignalPipe Companion API
  slug: signalpipe-io-companion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-companion-api-openapi.yml
- filename: signalpipe-io-health-api-openapi.yml
  format: yaml
  label: SignalPipe Health API
  slug: signalpipe-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-health-api-openapi.yml
- filename: signalpipe-io-products-api-openapi.yml
  format: yaml
  label: SignalPipe Products API
  slug: signalpipe-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-products-api-openapi.yml
- filename: signalpipe-io-quiet-hours-api-openapi.yml
  format: yaml
  label: SignalPipe Quiet Hours API
  slug: signalpipe-io-quiet-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-quiet-hours-api-openapi.yml
- filename: signalpipe-io-scout-api-openapi.yml
  format: yaml
  label: SignalPipe Scout API
  slug: signalpipe-io-scout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-scout-api-openapi.yml
- filename: signalpipe-io-signal-api-openapi.yml
  format: yaml
  label: SignalPipe Signal API
  slug: signalpipe-io-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-signal-api-openapi.yml
- filename: signalpipe-io-stations-api-openapi.yml
  format: yaml
  label: SignalPipe Stations API
  slug: signalpipe-io-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-stations-api-openapi.yml
- filename: signalpipe-io-sync-api-openapi.yml
  format: yaml
  label: SignalPipe Sync API
  slug: signalpipe-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalpipe-io/openapi/signalpipe-io-sync-api-openapi.yml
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
  domain: signalpipe.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 15:39:20 2027 GMT
  host: signalpipe.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 12:30:49 2027 GMT
  host: api.signalpipe.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SignalPipe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SignalPipe, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SignalPipe
provider_slug: signalpipe-io
slug: signalpipe-io-domain-security
source_filename: signalpipe-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signalpipe.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 15:39:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.signalpipe.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:30:49 2027 GMT\n  hsts: null\ndomains:\n- domain: signalpipe.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signalpipe-io/security/signalpipe-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Buying Intent
- Lead Scoring
- Automation
---
