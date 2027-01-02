---
api_specs:
- filename: conversoriaecnae-es-b-squeda-api-openapi.yml
  format: yaml
  label: Conversor IAE CNAE Búsqueda API
  slug: conversoriaecnae-es-b-squeda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversoriaecnae-es/openapi/conversoriaecnae-es-b-squeda-api-openapi.yml
- filename: conversoriaecnae-es-b2b-api-openapi.yml
  format: yaml
  label: Conversor IAE CNAE B2B API
  slug: conversoriaecnae-es-b2b-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversoriaecnae-es/openapi/conversoriaecnae-es-b2b-api-openapi.yml
- filename: conversoriaecnae-es-c-digos-api-openapi.yml
  format: yaml
  label: Conversor IAE CNAE Códigos API
  slug: conversoriaecnae-es-c-digos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversoriaecnae-es/openapi/conversoriaecnae-es-c-digos-api-openapi.yml
- filename: conversoriaecnae-es-cuenta-api-openapi.yml
  format: yaml
  label: Conversor IAE CNAE Cuenta API
  slug: conversoriaecnae-es-cuenta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversoriaecnae-es/openapi/conversoriaecnae-es-cuenta-api-openapi.yml
- filename: conversoriaecnae-es-fiscal-api-openapi.yml
  format: yaml
  label: Conversor IAE CNAE Fiscal API
  slug: conversoriaecnae-es-fiscal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversoriaecnae-es/openapi/conversoriaecnae-es-fiscal-api-openapi.yml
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
  domain: conversoriaecnae.es
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 07:24:52 2027 GMT
  host: www.conversoriaecnae.es
  hsts: true
  hsts_max_age: 63072000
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
name: Conversor IAE CNAE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Conversor IAE CNAE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Conversor IAE CNAE
provider_slug: conversoriaecnae-es
slug: conversoriaecnae-es-domain-security
source_filename: conversoriaecnae-es-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.conversoriaecnae.es\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 07:24:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: conversoriaecnae.es\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/conversoriaecnae-es/security/conversoriaecnae-es-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Tax
- Spain
- Business Classification
- CNAE
- IAE
- Open Data
- MCP
---
