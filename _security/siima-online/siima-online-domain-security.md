---
api_specs:
- filename: siima-online-checkout-api-openapi.yml
  format: yaml
  label: Siima Checkout API
  slug: siima-online-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siima-online/openapi/siima-online-checkout-api-openapi.yml
- filename: siima-online-health-api-openapi.yml
  format: yaml
  label: Siima Health API
  slug: siima-online-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siima-online/openapi/siima-online-health-api-openapi.yml
- filename: siima-online-plans-api-openapi.yml
  format: yaml
  label: Siima Plans API
  slug: siima-online-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siima-online/openapi/siima-online-plans-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: siima.online
    published: true
  dnssec: false
  dnssec_validated: false
  domain: siima.online
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb  2 15:55:17 2027 GMT
  host: siima.online
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  2 15:55:17 2027 GMT
  host: api.siima.online
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Siima Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Siima, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Siima
provider_slug: siima-online
slug: siima-online-domain-security
source_filename: siima-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: siima.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:55:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.siima.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:55:17 2027 GMT\n  hsts: null\ndomains:\n- domain: siima.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: siima.online\n     \
  \ alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/siima-online/security/siima-online-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- eSIM
- Mobile
- Connectivity
- Marketplace
- Company
---
