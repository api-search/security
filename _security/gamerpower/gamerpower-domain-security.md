---
api_specs:
- filename: gamerpower-filter-api-openapi.yml
  format: yaml
  label: GamerPower Filter API
  slug: gamerpower-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamerpower/openapi/gamerpower-filter-api-openapi.yml
- filename: gamerpower-giveaways-api-openapi.yml
  format: yaml
  label: GamerPower Giveaways API
  slug: gamerpower-giveaways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamerpower/openapi/gamerpower-giveaways-api-openapi.yml
- filename: gamerpower-worth-api-openapi.yml
  format: yaml
  label: GamerPower Worth API
  slug: gamerpower-worth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamerpower/openapi/gamerpower-worth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gamerpower.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 03:12:27 2027 GMT
  host: www.gamerpower.com
  hsts: true
  hsts_max_age: 16070400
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
name: GamerPower Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GamerPower, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GamerPower
provider_slug: gamerpower
slug: gamerpower-domain-security
source_filename: gamerpower-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gamerpower.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:12:27 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\ndomains:\n- domain: gamerpower.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gamerpower/security/gamerpower-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Giveaways
- Free Games
- Public APIs
- Gaming
- Video Games
---
