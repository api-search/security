---
api_specs:
- filename: chinakit-io-me-api-openapi.yml
  format: yaml
  label: ChinaKit Me API
  slug: chinakit-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinakit-io/openapi/chinakit-io-me-api-openapi.yml
- filename: chinakit-io-tools-api-openapi.yml
  format: yaml
  label: ChinaKit Tools API
  slug: chinakit-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinakit-io/openapi/chinakit-io-tools-api-openapi.yml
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
  domain: chinakit.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 03:20:41 2027 GMT
  host: chinakit.io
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
name: ChinaKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChinaKit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ChinaKit
provider_slug: chinakit-io
slug: chinakit-io-domain-security
source_filename: chinakit-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chinakit.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:20:41 2027 GMT\n  hsts: false\ndomains:\n- domain: chinakit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chinakit-io/security/chinakit-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Travel
- Visa
- Immigration
- Compliance
- Tax
- Payments
- China
- MCP
---
