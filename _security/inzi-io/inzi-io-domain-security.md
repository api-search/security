---
api_specs:
- filename: inzi-io-merchant-api-openapi.yml
  format: yaml
  label: inzi Merchant API
  slug: inzi-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inzi-io/openapi/inzi-io-merchant-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: inzi.io
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: inzilink.com
  spf: false
hosts:
- cert_expires: Mar 16 08:52:08 2027 GMT
  host: inzi.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 10 08:54:03 2027 GMT
  host: docs.inzilink.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  1 13:35:23 2027 GMT
  host: api.inzilink.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: inzi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for inzi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: inzi
provider_slug: inzi-io
slug: inzi-io-domain-security
source_filename: inzi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inzi.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 08:52:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.inzilink.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 08:54:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.inzilink.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:35:23 2027 GMT\n  hsts: null\ndomains:\n- domain: inzi.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: inzilink.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inzi-io/security/inzi-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Stablecoins
- Cryptocurrency
- Invoicing
- Payment Links
- Webhook
- x402
---
