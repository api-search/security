---
api_specs:
- filename: fundamentwebb-se-company-api-openapi.yml
  format: yaml
  label: Fundament Company API
  slug: fundamentwebb-se-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundamentwebb-se/openapi/fundamentwebb-se-company-api-openapi.yml
- filename: fundamentwebb-se-financials-api-openapi.yml
  format: yaml
  label: Fundament Financials API
  slug: fundamentwebb-se-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundamentwebb-se/openapi/fundamentwebb-se-financials-api-openapi.yml
- filename: fundamentwebb-se-free-api-openapi.yml
  format: yaml
  label: Fundament Free API
  slug: fundamentwebb-se-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundamentwebb-se/openapi/fundamentwebb-se-free-api-openapi.yml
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
  domain: fundamentwebb.se
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 13:22:53 2027 GMT
  host: fundamentwebb.se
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
- cert_expires: Mar  3 13:22:53 2027 GMT
  host: api.fundamentwebb.se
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fundament Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fundament, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fundament
provider_slug: fundamentwebb-se
slug: fundamentwebb-se-domain-security
source_filename: fundamentwebb-se-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fundamentwebb.se\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:22:53 2027 GMT\n  hsts: null\n- host: api.fundamentwebb.se\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:22:53 2027 GMT\n  hsts: false\ndomains:\n- domain: fundamentwebb.se\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fundamentwebb-se/security/fundamentwebb-se-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web Agency
- Web Design
- Small Business
- Sweden
- Jönköping
---
