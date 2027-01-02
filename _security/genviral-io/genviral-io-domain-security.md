---
api_specs:
- filename: genviral-io-openapi-generated.yml
  format: yaml
  label: genviral-io API
  slug: genviral-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genviral-io/openapi/_ae-authored/genviral-io-openapi-generated.yml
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
  domain: genviral.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 14:06:26 2027 GMT
  host: genviral.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 24 14:06:26 2027 GMT
  host: docs.genviral.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  9 21:23:26 2027 GMT
  host: api.genviral.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: genviral-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for genviral-io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: genviral-io
provider_slug: genviral-io
slug: genviral-io-domain-security
source_filename: genviral-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: genviral.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 14:06:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.genviral.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 14:06:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.genviral.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:23:26 2027 GMT\n  hsts: false\ndomains:\n- domain: genviral.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genviral-io/security/genviral-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media Scheduling
- AI Content Generation
- Hosted Accounts
- Analytics
- Multi-Platform Publishing
---
