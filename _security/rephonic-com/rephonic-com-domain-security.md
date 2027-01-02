---
api_specs:
- filename: rephonic-com-openapi-generated.yml
  format: yaml
  label: Rephonic API
  slug: rephonic-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rephonic-com/openapi/_ae-authored/rephonic-com-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rephonic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 26 12:42:42 2027 GMT
  host: rephonic.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 00:16:00 2027 GMT
  host: api.rephonic.com
  hsts: true
  hsts_max_age: 15724800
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
name: Rephonic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rephonic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rephonic
provider_slug: rephonic-com
slug: rephonic-com-domain-security
source_filename: rephonic-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rephonic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:42:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: api.rephonic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 00:16:00 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: rephonic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rephonic-com/security/rephonic-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Podcasts
- Marketing
- Data
- PR
- Software-as-a-Service
---
