---
api_specs:
- filename: rappi-openapi-generated.yml
  format: yaml
  label: Rappi API
  slug: rappi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rappi/openapi/_ae-authored/rappi-openapi-generated.yml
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
  domain: rappi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 15 17:05:44 2027 GMT
  host: www.rappi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 28 23:59:59 2026 GMT
  host: dev-portal.rappi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 22:33:39 2027 GMT
  host: api.dev.rappi.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rappi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rappi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rappi
provider_slug: rappi
slug: rappi-domain-security
source_filename: rappi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rappi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 17:05:44 2027 GMT\n  hsts: null\n- host: dev-portal.rappi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 23:59:59 2026 GMT\n  hsts: false\n- host: api.dev.rappi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 22:33:39 2027 GMT\n  hsts: null\ndomains:\n- domain: rappi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rappi/security/rappi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Delivery
- Food Delivery
- Grocery Delivery
- On-Demand
- Last Mile Delivery
- Logistics
- Super App
- Fintech
- Payments
- Marketplace
- Latin America
- Colombia
- Restaurant
---
