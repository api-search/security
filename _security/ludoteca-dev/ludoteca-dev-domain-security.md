---
api_specs:
- filename: ludoteca-dev-equivalencias-api-openapi.yml
  format: yaml
  label: ludoteca-dev Equivalencias API
  slug: ludoteca-dev-equivalencias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ludoteca-dev/openapi/ludoteca-dev-equivalencias-api-openapi.yml
- filename: ludoteca-dev-fichas-api-openapi.yml
  format: yaml
  label: ludoteca-dev Fichas API
  slug: ludoteca-dev-fichas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ludoteca-dev/openapi/ludoteca-dev-fichas-api-openapi.yml
- filename: ludoteca-dev-listados-api-openapi.yml
  format: yaml
  label: ludoteca-dev Listados API
  slug: ludoteca-dev-listados-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ludoteca-dev/openapi/ludoteca-dev-listados-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ludoteca.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 08:12:49 2027 GMT
  host: ludoteca.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ludoteca-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ludoteca-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ludoteca-dev
provider_slug: ludoteca-dev
slug: ludoteca-dev-domain-security
source_filename: ludoteca-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ludoteca.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 08:12:49 2027 GMT\n  hsts: false\ndomains:\n- domain: ludoteca.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ludoteca-dev/security/ludoteca-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Video Games
- Public APIs
- Open Data
---
