---
api_specs:
- filename: emmiudos-com-br-cobertura-api-openapi.yml
  format: yaml
  label: Em Miúdos Cobertura API
  slug: emmiudos-com-br-cobertura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-cobertura-api-openapi.yml
- filename: emmiudos-com-br-custas-api-openapi.yml
  format: yaml
  label: Em Miúdos Custas API
  slug: emmiudos-com-br-custas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-custas-api-openapi.yml
- filename: emmiudos-com-br-em-miudos-itcmd-e-custas-judiciais-com-fonte-api-openapi.yml
  format: yaml
  label: 'Em Miúdos Em Miúdos: ITCMD E Custas Judiciais Com Fonte API'
  slug: emmiudos-com-br-em-miudos-itcmd-e-custas-judiciais-com-fonte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-em-miudos-itcmd-e-custas-judiciais-com-fonte-api-openapi.yml
- filename: emmiudos-com-br-inventario-api-openapi.yml
  format: yaml
  label: Em Miúdos Inventario API
  slug: emmiudos-com-br-inventario-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-inventario-api-openapi.yml
- filename: emmiudos-com-br-itcmd-api-openapi.yml
  format: yaml
  label: Em Miúdos Itcmd API
  slug: emmiudos-com-br-itcmd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-itcmd-api-openapi.yml
- filename: emmiudos-com-br-openapi-json-api-openapi.yml
  format: yaml
  label: Em Miúdos Openapi.json API
  slug: emmiudos-com-br-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-openapi-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: emmiudos.com.br
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 23:51:43 2027 GMT
  host: emmiudos.com.br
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
name: Em Miúdos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Em Miúdos, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Em Miúdos
provider_slug: emmiudos-com-br
slug: emmiudos-com-br-domain-security
source_filename: emmiudos-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emmiudos.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:51:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: emmiudos.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emmiudos-com-br/security/emmiudos-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Brazil
- Tax
- ITCMD
- Court Fees
- Legal
- Probate
- MCP
- A2A
- Government Data
- Reference Data
---
