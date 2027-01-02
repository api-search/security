---
api_specs:
- filename: vizion-references-api-openapi.yml
  format: yaml
  label: Vizion References API
  slug: vizion-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vizion/openapi/vizion-references-api-openapi.yml
- filename: vizion-updates-api-openapi.yml
  format: yaml
  label: Vizion Updates API
  slug: vizion-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vizion/openapi/vizion-updates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vizionapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb  9 17:38:45 2027 GMT
  host: www.vizionapi.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 12 19:01:28 2027 GMT
  host: docs.vizionapi.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jun 16 05:16:48 2027 GMT
  host: prod.vizionapi.com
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
name: Vizion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vizion, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vizion
provider_slug: vizion
slug: vizion-domain-security
source_filename: vizion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vizionapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:38:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.vizionapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 19:01:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: prod.vizionapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 05:16:48 2027 GMT\n  hsts: null\ndomains:\n- domain: vizionapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n \
  \ txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vizion/security/vizion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Container Tracking
- Logistics
- Ocean Freight
- Shipping
- Supply Chain
- Webhook
- Freight
---
