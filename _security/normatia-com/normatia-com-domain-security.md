---
api_specs:
- filename: normatia-com-capas-y-cobertura-api-openapi.yml
  format: yaml
  label: Normatia Capas y cobertura API
  slug: normatia-com-capas-y-cobertura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-capas-y-cobertura-api-openapi.yml
- filename: normatia-com-comprobaciones-api-openapi.yml
  format: yaml
  label: Normatia Comprobaciones API
  slug: normatia-com-comprobaciones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-comprobaciones-api-openapi.yml
- filename: normatia-com-consultas-api-openapi.yml
  format: yaml
  label: Normatia Consultas API
  slug: normatia-com-consultas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-consultas-api-openapi.yml
- filename: normatia-com-cuenta-api-openapi.yml
  format: yaml
  label: Normatia Cuenta API
  slug: normatia-com-cuenta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-cuenta-api-openapi.yml
- filename: normatia-com-entorno-de-pruebas-api-openapi.yml
  format: yaml
  label: Normatia Entorno de pruebas API
  slug: normatia-com-entorno-de-pruebas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-entorno-de-pruebas-api-openapi.yml
- filename: normatia-com-municipios-api-openapi.yml
  format: yaml
  label: Normatia Municipios API
  slug: normatia-com-municipios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-municipios-api-openapi.yml
- filename: normatia-com-normativa-anterior-api-openapi.yml
  format: yaml
  label: Normatia Normativa (anterior) API
  slug: normatia-com-normativa-anterior-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-normativa-anterior-api-openapi.yml
- filename: normatia-com-normativa-api-openapi.yml
  format: yaml
  label: Normatia Normativa API
  slug: normatia-com-normativa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-normativa-api-openapi.yml
- filename: normatia-com-parcelas-api-openapi.yml
  format: yaml
  label: Normatia Parcelas API
  slug: normatia-com-parcelas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-parcelas-api-openapi.yml
- filename: normatia-com-proyectos-api-openapi.yml
  format: yaml
  label: Normatia Proyectos API
  slug: normatia-com-proyectos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-proyectos-api-openapi.yml
- filename: normatia-com-territorio-anterior-api-openapi.yml
  format: yaml
  label: Normatia Territorio (anterior) API
  slug: normatia-com-territorio-anterior-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-territorio-anterior-api-openapi.yml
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
  domain: normatia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  4 15:07:51 2027 GMT
  host: normatia.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 13:04:13 2027 GMT
  host: docs.normatia.com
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
- cert_expires: Jan 20 06:12:31 2027 GMT
  host: api.normatia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Normatia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Normatia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Normatia
provider_slug: normatia-com
slug: normatia-com-domain-security
source_filename: normatia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: normatia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 15:07:51 2027 GMT\n  hsts: false\n- host: docs.normatia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:04:13 2027 GMT\n  hsts: false\n- host: api.normatia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 06:12:31 2027 GMT\n  hsts: null\ndomains:\n- domain: normatia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/normatia-com/security/normatia-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Architecture
- Engineering
- Construction
- Regulatory
- Artificial Intelligence
---
