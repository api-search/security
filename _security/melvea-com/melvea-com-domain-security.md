---
api_specs:
- filename: melvea-com-free-api-openapi.yml
  format: yaml
  label: Melvea Free API
  slug: melvea-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melvea-com/openapi/melvea-com-free-api-openapi.yml
- filename: melvea-com-x402-api-openapi.yml
  format: yaml
  label: Melvea X402 API
  slug: melvea-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/melvea-com/openapi/melvea-com-x402-api-openapi.yml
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
  domain: melvea.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 20:00:29 2027 GMT
  host: melvea.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 21:37:53 2027 GMT
  host: api.melvea.com
  hsts: false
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
name: Melvea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Melvea, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Melvea
provider_slug: melvea-com
slug: melvea-com-domain-security
source_filename: melvea-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: melvea.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:00:29 2027 GMT\n  hsts: false\n- host: api.melvea.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:37:53 2027 GMT\n  hsts: false\ndomains:\n- domain: melvea.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/melvea-com/security/melvea-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Honey
- Food
- Media
- Data
- Consumer
---
