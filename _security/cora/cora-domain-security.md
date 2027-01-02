---
api_specs:
- filename: cora-balance-api-openapi.yml
  format: yaml
  label: Cora Balance API
  slug: cora-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-balance-api-openapi.yml
- filename: cora-banks-api-openapi.yml
  format: yaml
  label: Cora Banks API
  slug: cora-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-banks-api-openapi.yml
- filename: cora-boletos-v2-api-openapi.yml
  format: yaml
  label: Cora Boletos V2 API
  slug: cora-boletos-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-boletos-v2-api-openapi.yml
- filename: cora-businesses-api-openapi.yml
  format: yaml
  label: Cora Businesses API
  slug: cora-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-businesses-api-openapi.yml
- filename: cora-credentials-api-openapi.yml
  format: yaml
  label: Cora Credentials API
  slug: cora-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-credentials-api-openapi.yml
- filename: cora-dados-de-conta-api-openapi.yml
  format: yaml
  label: Cora Dados De Conta API
  slug: cora-dados-de-conta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-dados-de-conta-api-openapi.yml
- filename: cora-initiate-api-openapi.yml
  format: yaml
  label: Cora Initiate API
  slug: cora-initiate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-initiate-api-openapi.yml
- filename: cora-issuer-api-openapi.yml
  format: yaml
  label: Cora Issuer API
  slug: cora-issuer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-issuer-api-openapi.yml
- filename: cora-notifications-api-openapi.yml
  format: yaml
  label: Cora Notifications API
  slug: cora-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-notifications-api-openapi.yml
- filename: cora-pagamento-de-impostos-api-openapi.yml
  format: yaml
  label: Cora Pagamento De Impostos API
  slug: cora-pagamento-de-impostos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-pagamento-de-impostos-api-openapi.yml
- filename: cora-pay-api-openapi.yml
  format: yaml
  label: Cora Pay API
  slug: cora-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-pay-api-openapi.yml
- filename: cora-service-receipt-api-openapi.yml
  format: yaml
  label: Cora Service Receipt API
  slug: cora-service-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-service-receipt-api-openapi.yml
- filename: cora-statement-api-openapi.yml
  format: yaml
  label: Cora Statement API
  slug: cora-statement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cora/openapi/cora-statement-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cora.com.br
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
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Jan 21 18:48:11 2027 GMT
  host: www.cora.com.br
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 20:46:43 2027 GMT
  host: developers.cora.com.br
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
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: matls-clients.api.cora.com.br
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cora, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Cora
provider_slug: cora
slug: cora-domain-security
source_filename: cora-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cora.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 18:48:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.cora.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 20:46:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: matls-clients.api.cora.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cora.com.br\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - notion\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cora/security/cora-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Banking
- Brazil
- Payments
- Pix
- Boleto
- Invoicing
- Small Business
- Fintech
- Banking as a Service
---
