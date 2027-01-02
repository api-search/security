---
api_specs:
- filename: argenfields-com-emergencias-api-openapi.yml
  format: yaml
  label: ArgenFields Emergencias API
  slug: argenfields-com-emergencias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-emergencias-api-openapi.yml
- filename: argenfields-com-eudr-api-openapi.yml
  format: yaml
  label: ArgenFields Eudr API
  slug: argenfields-com-eudr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-eudr-api-openapi.yml
- filename: argenfields-com-eventos-api-openapi.yml
  format: yaml
  label: ArgenFields Eventos API
  slug: argenfields-com-eventos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-eventos-api-openapi.yml
- filename: argenfields-com-historia-api-openapi.yml
  format: yaml
  label: ArgenFields Historia API
  slug: argenfields-com-historia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-historia-api-openapi.yml
- filename: argenfields-com-normas-api-openapi.yml
  format: yaml
  label: ArgenFields Normas API
  slug: argenfields-com-normas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-normas-api-openapi.yml
- filename: argenfields-com-noticias-api-openapi.yml
  format: yaml
  label: ArgenFields Noticias API
  slug: argenfields-com-noticias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-noticias-api-openapi.yml
- filename: argenfields-com-precios-api-openapi.yml
  format: yaml
  label: ArgenFields Precios API
  slug: argenfields-com-precios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-precios-api-openapi.yml
- filename: argenfields-com-suelo-api-openapi.yml
  format: yaml
  label: ArgenFields Suelo API
  slug: argenfields-com-suelo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-suelo-api-openapi.yml
- filename: argenfields-com-tierra-api-openapi.yml
  format: yaml
  label: ArgenFields Tierra API
  slug: argenfields-com-tierra-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-tierra-api-openapi.yml
- filename: argenfields-com-valor-api-openapi.yml
  format: yaml
  label: ArgenFields Valor API
  slug: argenfields-com-valor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-valor-api-openapi.yml
- filename: argenfields-com-zona-api-openapi.yml
  format: yaml
  label: ArgenFields Zona API
  slug: argenfields-com-zona-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-zona-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: argenfields.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 17:11:00 2027 GMT
  host: www.argenfields.com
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
name: ArgenFields Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ArgenFields, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ArgenFields
provider_slug: argenfields-com
slug: argenfields-com-domain-security
source_filename: argenfields-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.argenfields.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 17:11:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: argenfields.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/argenfields-com/security/argenfields-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agriculture
- Farmland
- Geospatial
- Soil Data
- Land Valuation
- EUDR
- Commodity Prices
- Latin America
- MCP
---
