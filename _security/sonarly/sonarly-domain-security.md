---
api_specs:
- filename: sonarly-bugs-api-openapi.yml
  format: yaml
  label: Sonarly Bugs API
  slug: sonarly-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonarly/openapi/sonarly-bugs-api-openapi.yml
- filename: sonarly-incidents-api-openapi.yml
  format: yaml
  label: Sonarly Incidents API
  slug: sonarly-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonarly/openapi/sonarly-incidents-api-openapi.yml
- filename: sonarly-setup-api-openapi.yml
  format: yaml
  label: Sonarly Setup API
  slug: sonarly-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonarly/openapi/sonarly-setup-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sonarly.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 01:06:40 2027 GMT
  host: www.sonarly.com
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
- cert_expires: Mar  3 01:06:40 2027 GMT
  host: sonarly.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sonarly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sonarly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sonarly
provider_slug: sonarly
slug: sonarly-domain-security
source_filename: sonarly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sonarly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:06:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sonarly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:06:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sonarly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sonarly/security/sonarly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Reliability
- Observability
- Monitoring
- Bug Detection
- Incident Management
- Root Cause Analysis
- AI Agents
- Developer Tools
- DevOps
---
