---
api_specs:
- filename: signalband-net-account-api-openapi.yml
  format: yaml
  label: Signal Band Account API
  slug: signalband-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-account-api-openapi.yml
- filename: signalband-net-checkout-api-openapi.yml
  format: yaml
  label: Signal Band Checkout API
  slug: signalband-net-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-checkout-api-openapi.yml
- filename: signalband-net-engines-api-openapi.yml
  format: yaml
  label: Signal Band Engines API
  slug: signalband-net-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-engines-api-openapi.yml
- filename: signalband-net-offers-api-openapi.yml
  format: yaml
  label: Signal Band Offers API
  slug: signalband-net-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-offers-api-openapi.yml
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
  domain: signalband.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 06:16:04 2027 GMT
  host: signalband.net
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Signal Band Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Signal Band, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Signal Band
provider_slug: signalband-net
slug: signalband-net-domain-security
source_filename: signalband-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signalband.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:16:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: signalband.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signalband-net/security/signalband-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Decision Intelligence
- Software-as-a-Service
- Cybersecurity
- Data Analytics
- Australia
---
