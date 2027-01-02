---
api_specs:
- filename: dontbreak-io-openapi-generated.yml
  format: yaml
  label: DontBreak CI/CD API
  slug: dontbreak-ci-cd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dontbreak-io/openapi/_ae-authored/dontbreak-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dontbreak.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: May 28 13:35:08 2027 GMT
  host: dontbreak.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DontBreak Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DontBreak, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DontBreak
provider_slug: dontbreak-io
slug: dontbreak-io-domain-security
source_filename: dontbreak-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dontbreak.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 13:35:08 2027 GMT\n  hsts: false\ndomains:\n- domain: dontbreak.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dontbreak-io/security/dontbreak-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Synthetic Monitoring
- Checkout Monitoring
- End-to-End Testing
- E-Commerce
- Shopify
- WooCommerce
- CI/CD
- MCP
- No-Code Testing
---
