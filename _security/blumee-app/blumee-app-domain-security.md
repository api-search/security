---
api_specs:
- filename: blumee-app-catalog-api-openapi.yml
  format: yaml
  label: Blumee Catalog API
  slug: blumee-app-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blumee-app/openapi/blumee-app-catalog-api-openapi.yml
- filename: blumee-app-search-api-openapi.yml
  format: yaml
  label: Blumee Search API
  slug: blumee-app-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blumee-app/openapi/blumee-app-search-api-openapi.yml
- filename: blumee-app-service-api-openapi.yml
  format: yaml
  label: Blumee Service API
  slug: blumee-app-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blumee-app/openapi/blumee-app-service-api-openapi.yml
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
  domain: blumee.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 04:44:30 2027 GMT
  host: blumee.app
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
- cert_expires: Feb  9 15:28:46 2027 GMT
  host: api.blumee.app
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
name: Blumee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blumee, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Blumee
provider_slug: blumee-app
slug: blumee-app-domain-security
source_filename: blumee-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blumee.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:44:30 2027 GMT\n  hsts: false\n- host: api.blumee.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:28:46 2027 GMT\n  hsts: null\ndomains:\n- domain: blumee.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blumee-app/security/blumee-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Flower Delivery
- E-Commerce
- Germany
- Mobile App
- Online Shopping
---
