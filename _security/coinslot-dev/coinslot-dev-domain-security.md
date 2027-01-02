---
api_specs:
- filename: coinslot-dev-openapi-generated.yml
  format: yaml
  label: Coinslot API
  slug: coinslot-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinslot-dev/openapi/_ae-authored/coinslot-dev-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coinslot.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 17:23:42 2027 GMT
  host: coinslot.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Coinslot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coinslot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Coinslot
provider_slug: coinslot-dev
slug: coinslot-dev-domain-security
source_filename: coinslot-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coinslot.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 17:23:42 2027 GMT\n  hsts: false\ndomains:\n- domain: coinslot.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coinslot-dev/security/coinslot-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Micro-API
- Payments
- Automation
- Machine Learning
---
