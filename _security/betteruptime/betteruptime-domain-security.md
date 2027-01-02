---
api_specs:
- filename: betteruptime-heartbeats-api-openapi.yml
  format: yaml
  label: Better Uptime Heartbeats API
  slug: betteruptime-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betteruptime/openapi/betteruptime-heartbeats-api-openapi.yml
- filename: betteruptime-incidents-api-openapi.yml
  format: yaml
  label: Better Uptime Incidents API
  slug: betteruptime-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betteruptime/openapi/betteruptime-incidents-api-openapi.yml
- filename: betteruptime-monitors-api-openapi.yml
  format: yaml
  label: Better Uptime Monitors API
  slug: betteruptime-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betteruptime/openapi/betteruptime-monitors-api-openapi.yml
- filename: betteruptime-status-pages-api-openapi.yml
  format: yaml
  label: Better Uptime Status Pages API
  slug: betteruptime-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betteruptime/openapi/betteruptime-status-pages-api-openapi.yml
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
  domain: betterstack.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - zoom
hosts:
- cert_expires: Feb  9 15:38:06 2027 GMT
  host: betterstack.com
  hsts: true
  hsts_max_age: 63113904
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 00:08:05 2027 GMT
  host: uptime.betterstack.com
  hsts: true
  hsts_max_age: 63113904
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Better Uptime Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Better Uptime, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Better Uptime
provider_slug: betteruptime
slug: betteruptime-domain-security
source_filename: betteruptime-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: betterstack.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:38:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63113904\n- host: uptime.betterstack.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 00:08:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63113904\ndomains:\n- domain: betterstack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/betteruptime/security/betteruptime-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Uptime Monitoring
- Incident Management
- Status Pages
- On-Call Scheduling
- Observability
- DevOps
---
