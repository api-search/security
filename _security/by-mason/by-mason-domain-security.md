---
api_specs:
- filename: by-mason-openapi-generated.yml
  format: yaml
  label: By Mason API
  slug: by-mason-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/by-mason/openapi/_ae-authored/by-mason-openapi-generated.yml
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
  domain: bymason.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Feb 10 09:54:30 2027 GMT
  host: www.bymason.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 11:34:51 2027 GMT
  host: docs.bymason.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 13:14:57 2027 GMT
  host: api.bymason.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: By Mason Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for By Mason, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: By Mason
provider_slug: by-mason
slug: by-mason-domain-security
source_filename: by-mason-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bymason.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 09:54:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.bymason.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:34:51 2027 GMT\n  hsts: false\n- host: api.bymason.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 13:14:57 2027 GMT\n  hsts: null\ndomains:\n- domain: bymason.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/by-mason/security/by-mason-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IoT
- Device Management
- Enterprise Hardware
- Fleet Management
- Rugged Devices
- Healthcare
- Logistics
- Retail
---
