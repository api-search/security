---
api_specs:
- filename: qlty-openapi.yml
  format: yaml
  label: Qlty CLI
  slug: qlty-cli
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlty/openapi/_original/qlty-openapi.yml
- filename: qlty-openapi.yml
  format: yaml
  label: Qlty Coverage Upload
  slug: qlty-coverage-upload
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlty/openapi/_original/qlty-openapi.yml
- filename: qlty-openapi.yml
  format: yaml
  label: Qlty Cloud API
  slug: qlty-cloud
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlty/openapi/_original/qlty-openapi.yml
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
  domain: qlty.sh
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: qlty.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 06:05:55 2027 GMT
  host: docs.qlty.sh
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Qlty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qlty, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Qlty
provider_slug: qlty
slug: qlty-domain-security
source_filename: qlty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qlty.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.qlty.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 06:05:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qlty.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qlty/security/qlty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Code Quality
- Code Coverage
- Static Analysis
- Linting
- Developer Tools
---
