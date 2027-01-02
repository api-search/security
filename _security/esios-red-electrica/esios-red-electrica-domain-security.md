---
api_specs:
- filename: esios-red-electrica-archives-api-openapi.yml
  format: yaml
  label: Red Electrica (e-sios) Archives API
  slug: esios-red-electrica-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esios-red-electrica/openapi/esios-red-electrica-archives-api-openapi.yml
- filename: esios-red-electrica-calculator-data-api-openapi.yml
  format: yaml
  label: Red Electrica (e-sios) Calculator Data API
  slug: esios-red-electrica-calculator-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esios-red-electrica/openapi/esios-red-electrica-calculator-data-api-openapi.yml
- filename: esios-red-electrica-contents-api-openapi.yml
  format: yaml
  label: Red Electrica (e-sios) Contents API
  slug: esios-red-electrica-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esios-red-electrica/openapi/esios-red-electrica-contents-api-openapi.yml
- filename: esios-red-electrica-es-api-openapi.yml
  format: yaml
  label: Red Electrica (e-sios) Es API
  slug: esios-red-electrica-es-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esios-red-electrica/openapi/esios-red-electrica-es-api-openapi.yml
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
  domain: ree.es
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 21 15:14:02 2027 GMT
  host: www.esios.ree.es
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 15:14:02 2027 GMT
  host: api.esios.ree.es
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Red Electrica (e-sios) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Red Electrica (e-sios), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Red Electrica (e-sios)
provider_slug: esios-red-electrica
slug: esios-red-electrica-domain-security
source_filename: esios-red-electrica-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.esios.ree.es\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 15:14:02 2027 GMT\n  hsts: null\n- host: api.esios.ree.es\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 15:14:02 2027 GMT\n  hsts: null\ndomains:\n- domain: ree.es\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/esios-red-electrica/security/esios-red-electrica-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Energy
- Data
- Spain
---
