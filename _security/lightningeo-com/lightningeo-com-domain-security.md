---
api_specs:
- filename: lightningeo-com-buscar-api-openapi.yml
  format: yaml
  label: Lightning AI Visibility Buscar API
  slug: lightningeo-com-buscar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightningeo-com/openapi/lightningeo-com-buscar-api-openapi.yml
- filename: lightningeo-com-catalogo-api-openapi.yml
  format: yaml
  label: Lightning AI Visibility Catalogo API
  slug: lightningeo-com-catalogo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightningeo-com/openapi/lightningeo-com-catalogo-api-openapi.yml
- filename: lightningeo-com-descarga-api-openapi.yml
  format: yaml
  label: Lightning AI Visibility Descarga API
  slug: lightningeo-com-descarga-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightningeo-com/openapi/lightningeo-com-descarga-api-openapi.yml
- filename: lightningeo-com-estudio-api-openapi.yml
  format: yaml
  label: Lightning AI Visibility Estudio API
  slug: lightningeo-com-estudio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightningeo-com/openapi/lightningeo-com-estudio-api-openapi.yml
- filename: lightningeo-com-metricas-api-openapi.yml
  format: yaml
  label: Lightning AI Visibility Metricas API
  slug: lightningeo-com-metricas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightningeo-com/openapi/lightningeo-com-metricas-api-openapi.yml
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
  domain: lightningeo.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 05:27:46 2027 GMT
  host: www.lightningeo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 10:13:30 2027 GMT
  host: api.lightningeo.com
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
name: Lightning AI Visibility Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightning AI Visibility, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Lightning AI Visibility
provider_slug: lightningeo-com
slug: lightningeo-com-domain-security
source_filename: lightningeo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lightningeo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 05:27:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lightningeo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:13:30 2027 GMT\n  hsts: false\ndomains:\n- domain: lightningeo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightningeo-com/security/lightningeo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Consulting
- Visibility
- Argentina
- Marketing
---
