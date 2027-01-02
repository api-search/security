---
api_specs:
- filename: swanum-com-comps-api-openapi.yml
  format: yaml
  label: Comps — Vinted sold prices Comps API
  slug: swanum-com-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swanum-com/openapi/swanum-com-comps-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: swanum.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 03:58:42 2027 GMT
  host: swanum.com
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
name: Comps — Vinted sold prices Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Comps — Vinted sold prices, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Comps — Vinted sold prices
provider_slug: swanum-com
slug: swanum-com-domain-security
source_filename: swanum-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swanum.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:58:42 2027 GMT\n  hsts: false\ndomains:\n- domain: swanum.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swanum-com/security/swanum-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Vinted
- PriceData
- Marketplace
- Europe
---
