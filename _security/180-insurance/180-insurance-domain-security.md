---
api_specs:
- filename: 180-insurance-cota-es-api-openapi.yml
  format: yaml
  label: 180 Insurance Cotações API
  slug: 180-insurance-cota-es-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/180-insurance/openapi/180-insurance-cota-es-api-openapi.yml
- filename: 180-insurance-produtos-api-openapi.yml
  format: yaml
  label: 180 Insurance Produtos API
  slug: 180-insurance-produtos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/180-insurance/openapi/180-insurance-produtos-api-openapi.yml
- filename: 180-insurance-propostas-api-openapi.yml
  format: yaml
  label: 180 Insurance Propostas API
  slug: 180-insurance-propostas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/180-insurance/openapi/180-insurance-propostas-api-openapi.yml
- filename: 180-insurance-renova-es-api-openapi.yml
  format: yaml
  label: 180 Insurance Renovações API
  slug: 180-insurance-renova-es-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/180-insurance/openapi/180-insurance-renova-es-api-openapi.yml
- filename: 180-insurance-sinistros-api-openapi.yml
  format: yaml
  label: 180 Insurance Sinistros API
  slug: 180-insurance-sinistros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/180-insurance/openapi/180-insurance-sinistros-api-openapi.yml
- filename: 180-insurance-vendas-api-openapi.yml
  format: yaml
  label: 180 Insurance Vendas API
  slug: 180-insurance-vendas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/180-insurance/openapi/180-insurance-vendas-api-openapi.yml
- filename: 180-insurance-webhooks-api-openapi.yml
  format: yaml
  label: 180 Insurance Webhooks API
  slug: 180-insurance-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/180-insurance/openapi/180-insurance-webhooks-api-openapi.yml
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
  domain: 180s.com.br
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb  1 16:14:14 2027 GMT
  host: 180s.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 16:42:51 2027 GMT
  host: docs.180s.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: sagas.staging.180s.com.br
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 180 Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 180 Insurance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 180 Insurance
provider_slug: 180-insurance
slug: 180-insurance-domain-security
source_filename: 180-insurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 180s.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 16:14:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.180s.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 16:42:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sagas.staging.180s.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: 180s.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n \
  \ null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/180-insurance/security/180-insurance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurtech
- Insurance
- Embedded Insurance
- Brazil
- Fintech
- Webhook
---
