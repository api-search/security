---
api_specs:
- filename: tastyrock-items-api-openapi.yml
  format: yaml
  label: TastyRock Items API
  slug: tastyrock-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tastyrock/openapi/tastyrock-items-api-openapi.yml
- filename: tastyrock-market-api-openapi.yml
  format: yaml
  label: TastyRock Market API
  slug: tastyrock-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tastyrock/openapi/tastyrock-market-api-openapi.yml
- filename: tastyrock-stores-api-openapi.yml
  format: yaml
  label: TastyRock Stores API
  slug: tastyrock-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tastyrock/openapi/tastyrock-stores-api-openapi.yml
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
  domain: tastyrock.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar  3 07:00:59 2027 GMT
  host: tastyrock.com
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
name: TastyRock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TastyRock, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TastyRock
provider_slug: tastyrock
slug: tastyrock-domain-security
source_filename: tastyrock-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tastyrock.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 07:00:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tastyrock.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tastyrock/security/tastyrock-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketplace
- Steam
- P2P
- Music
- Recording
---
