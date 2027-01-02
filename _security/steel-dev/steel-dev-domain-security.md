---
api_specs:
- filename: steel-dev-files-api-openapi.yml
  format: yaml
  label: Steel Files API
  slug: steel-dev-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steel-dev/openapi/steel-dev-files-api-openapi.yml
- filename: steel-dev-quick-actions-api-openapi.yml
  format: yaml
  label: Steel Quick Actions API
  slug: steel-dev-quick-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steel-dev/openapi/steel-dev-quick-actions-api-openapi.yml
- filename: steel-dev-session-actions-api-openapi.yml
  format: yaml
  label: Steel Session Actions API
  slug: steel-dev-session-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steel-dev/openapi/steel-dev-session-actions-api-openapi.yml
- filename: steel-dev-sessions-api-openapi.yml
  format: yaml
  label: Steel Sessions API
  slug: steel-dev-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steel-dev/openapi/steel-dev-sessions-api-openapi.yml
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
  domain: steel.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 04:24:14 2027 GMT
  host: steel.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 06:19:58 2027 GMT
  host: docs.steel.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 00:47:36 2027 GMT
  host: api.steel.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Steel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Steel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Steel
provider_slug: steel-dev
slug: steel-dev-domain-security
source_filename: steel-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: steel.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 04:24:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.steel.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 06:19:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.steel.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 00:47:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: steel.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/steel-dev/security/steel-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Browser
- Browser Automation
- Web Scraping
- AI Agents
- Open Source
---
