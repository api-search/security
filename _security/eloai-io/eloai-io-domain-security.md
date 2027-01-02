---
api_specs:
- filename: eloai-io-days-api-openapi.yml
  format: yaml
  label: Elo Days API
  slug: eloai-io-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-days-api-openapi.yml
- filename: eloai-io-me-api-openapi.yml
  format: yaml
  label: Elo Me API
  slug: eloai-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-me-api-openapi.yml
- filename: eloai-io-meals-api-openapi.yml
  format: yaml
  label: Elo Meals API
  slug: eloai-io-meals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-meals-api-openapi.yml
- filename: eloai-io-sleep-api-openapi.yml
  format: yaml
  label: Elo Sleep API
  slug: eloai-io-sleep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-sleep-api-openapi.yml
- filename: eloai-io-tasks-api-openapi.yml
  format: yaml
  label: Elo Tasks API
  slug: eloai-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-tasks-api-openapi.yml
- filename: eloai-io-workouts-api-openapi.yml
  format: yaml
  label: Elo Workouts API
  slug: eloai-io-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-workouts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eloai.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 15:14:43 2027 GMT
  host: eloai.io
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
name: Elo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Elo
provider_slug: eloai-io
slug: eloai-io-domain-security
source_filename: eloai-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eloai.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 15:14:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: eloai.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eloai-io/security/eloai-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Personal Productivity
- Health Data
- Wellness
- Mobile App
- Personal Data
- MCP
- A2A
- read-only API
- AI Assistant
---
