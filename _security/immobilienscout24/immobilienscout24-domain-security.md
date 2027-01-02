---
api_specs:
- filename: immobilienscout24-openapi-generated.yml
  format: yaml
  label: ImmobilienScout24 API
  slug: immobilienscout24-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immobilienscout24/openapi/_ae-authored/immobilienscout24-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: immobilienscout24.de
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May  4 23:59:59 2027 GMT
  host: www.immobilienscout24.de
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: api.immobilienscout24.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: rest.immobilienscout24.de
  hsts: null
  https: true
  https_record:
    alpn:
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ImmobilienScout24 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ImmobilienScout24, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ImmobilienScout24
provider_slug: immobilienscout24
slug: immobilienscout24-domain-security
source_filename: immobilienscout24-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.immobilienscout24.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: null\n- host: api.immobilienscout24.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: false\n- host: rest.immobilienscout24.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: immobilienscout24.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/immobilienscout24/security/immobilienscout24-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Real Estate
- Marketplace
- Germany
- Property Listings
- OAuth
- Search
- Construction Financing
---
