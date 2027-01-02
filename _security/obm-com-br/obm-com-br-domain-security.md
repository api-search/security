---
api_specs:
- filename: obm-com-br-a-es-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Ações API
  slug: obm-com-br-a-es-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-a-es-api-openapi.yml
- filename: obm-com-br-bdrs-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market BDRs API
  slug: obm-com-br-bdrs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-bdrs-api-openapi.yml
- filename: obm-com-br-busca-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Busca API
  slug: obm-com-br-busca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-busca-api-openapi.yml
- filename: obm-com-br-conta-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Conta API
  slug: obm-com-br-conta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-conta-api-openapi.yml
- filename: obm-com-br-etfs-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market ETFs API
  slug: obm-com-br-etfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-etfs-api-openapi.yml
- filename: obm-com-br-fiis-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market FIIs API
  slug: obm-com-br-fiis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-fiis-api-openapi.yml
- filename: obm-com-br-fontes-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Fontes API
  slug: obm-com-br-fontes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-fontes-api-openapi.yml
- filename: obm-com-br-fundos-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Fundos API
  slug: obm-com-br-fundos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-fundos-api-openapi.yml
- filename: obm-com-br-ndices-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Índices API
  slug: obm-com-br-ndices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-ndices-api-openapi.yml
- filename: obm-com-br-renda-fixa-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Renda fixa API
  slug: obm-com-br-renda-fixa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-renda-fixa-api-openapi.yml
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
  domain: obm.com.br
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 15:28:44 2027 GMT
  host: obm.com.br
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
- cert_expires: Feb 11 15:28:44 2027 GMT
  host: api.obm.com.br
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OBM - Open Brazil Market Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OBM - Open Brazil Market, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OBM - Open Brazil Market
provider_slug: obm-com-br
slug: obm-com-br-domain-security
source_filename: obm-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: obm.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:28:44 2027 GMT\n  hsts: null\n- host: api.obm.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:28:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: obm.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/obm-com-br/security/obm-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Data
- Brazil
---
