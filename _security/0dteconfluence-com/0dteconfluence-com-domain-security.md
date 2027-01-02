---
api_specs:
- filename: 0dteconfluence-com-openapi-generated.yml
  format: yaml
  label: 0DTE Confluence API
  slug: 0dteconfluence-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0dteconfluence-com/openapi/_ae-authored/0dteconfluence-com-openapi-generated.yml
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
  domain: 0dteconfluence.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 21:49:22 2027 GMT
  host: 0dteconfluence.com
  hsts: false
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
- cert_expires: Feb  1 18:42:25 2027 GMT
  host: api.0dteconfluence.com
  hsts: null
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
name: 0DTE Confluence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 0DTE Confluence, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 0DTE Confluence
provider_slug: 0dteconfluence-com
slug: 0dteconfluence-com-domain-security
source_filename: 0dteconfluence-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 0dteconfluence.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:49:22 2027 GMT\n  hsts: false\n- host: api.0dteconfluence.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 18:42:25 2027 GMT\n  hsts: null\ndomains:\n- domain: 0dteconfluence.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/0dteconfluence-com/security/0dteconfluence-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Trading
- Options
- Market Data
- Analytics
- Finance
- Company
---
