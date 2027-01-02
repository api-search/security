---
api_specs:
- filename: pantry-basket-api-openapi.yml
  format: yaml
  label: Pantry Basket API
  slug: pantry-basket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pantry/openapi/pantry-basket-api-openapi.yml
- filename: pantry-pantry-api-openapi.yml
  format: yaml
  label: Pantry API
  slug: pantry-pantry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pantry/openapi/pantry-pantry-api-openapi.yml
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
  domain: getpantry.cloud
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 17:05:51 2027 GMT
  host: getpantry.cloud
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
name: Pantry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pantry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Pantry
provider_slug: pantry
slug: pantry-domain-security
source_filename: pantry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getpantry.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:05:51 2027 GMT\n  hsts: false\ndomains:\n- domain: getpantry.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pantry/security/pantry-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data Storage
- Developer Tools
- JSON
---
