---
api_specs:
- filename: advplan-com-br-casos-api-openapi.yml
  format: yaml
  label: AdvPlan Casos API
  slug: advplan-com-br-casos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advplan-com-br/openapi/advplan-com-br-casos-api-openapi.yml
- filename: advplan-com-br-clientes-api-openapi.yml
  format: yaml
  label: AdvPlan Clientes API
  slug: advplan-com-br-clientes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advplan-com-br/openapi/advplan-com-br-clientes-api-openapi.yml
- filename: advplan-com-br-cobran-as-api-openapi.yml
  format: yaml
  label: AdvPlan Cobranças API
  slug: advplan-com-br-cobran-as-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advplan-com-br/openapi/advplan-com-br-cobran-as-api-openapi.yml
- filename: advplan-com-br-documentos-api-openapi.yml
  format: yaml
  label: AdvPlan Documentos API
  slug: advplan-com-br-documentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advplan-com-br/openapi/advplan-com-br-documentos-api-openapi.yml
- filename: advplan-com-br-prazos-api-openapi.yml
  format: yaml
  label: AdvPlan Prazos API
  slug: advplan-com-br-prazos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advplan-com-br/openapi/advplan-com-br-prazos-api-openapi.yml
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
  domain: advplan.com.br
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 13:04:49 2027 GMT
  host: advplan.com.br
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
- cert_expires: Feb  5 18:52:48 2027 GMT
  host: ws.advplan.com.br
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 09:06:21 2027 GMT
  host: lp.advplan.com.br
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AdvPlan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AdvPlan, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AdvPlan
provider_slug: advplan-com-br
slug: advplan-com-br-domain-security
source_filename: advplan-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: advplan.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 13:04:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ws.advplan.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 18:52:48 2027 GMT\n  hsts: null\n- host: lp.advplan.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 09:06:21 2027 GMT\n  hsts: null\ndomains:\n- domain: advplan.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/advplan-com-br/security/advplan-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Legal Tech
- Artificial Intelligence
- Software
- Brazil
- Law Practice
---
