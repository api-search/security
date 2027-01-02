---
api_specs:
- filename: ybug-io-openapi-generated.yml
  format: yaml
  label: Ybug API
  slug: ybug-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ybug-io/openapi/_ae-authored/ybug-io-openapi-generated.yml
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
  domain: ybug.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 19:12:53 2027 GMT
  host: ybug.io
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
- cert_expires: Mar  3 03:32:34 2027 GMT
  host: api.ybug.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ybug Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ybug, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ybug
provider_slug: ybug-io
slug: ybug-io-domain-security
source_filename: ybug-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ybug.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:12:53 2027 GMT\n  hsts: false\n- host: api.ybug.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 03:32:34 2027 GMT\n  hsts: false\ndomains:\n- domain: ybug.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ybug-io/security/ybug-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Visual Bug Reporting
- Feedback Tool
- Web Integration
- Software-as-a-Service
- Customer Service
---
