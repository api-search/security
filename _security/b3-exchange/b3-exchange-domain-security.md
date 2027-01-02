---
api_specs:
- filename: b3-exchange-investor-position-openapi.json
  format: json
  label: B3 Investor Area (Área do Investidor) APIs
  slug: b3-investor-area-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b3-exchange/openapi/b3-exchange-investor-position-openapi.json
- filename: b3-exchange-tesouro-direto-bonds-openapi.json
  format: json
  label: B3 Tesouro Direto APIs
  slug: b3-tesouro-direto-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b3-exchange/openapi/b3-exchange-tesouro-direto-bonds-openapi.json
- filename: b3-exchange-otc-public-info-openapi.json
  format: json
  label: B3 OTC (Balcão) APIs
  slug: b3-otc-balcao-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b3-exchange/openapi/b3-exchange-otc-public-info-openapi.json
- filename: b3-exchange-core-calculation-openapi.json
  format: json
  label: B3 Listed Markets (Listados) APIs
  slug: b3-listed-markets-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b3-exchange/openapi/b3-exchange-core-calculation-openapi.json
- filename: b3-exchange-isin-openapi.json
  format: json
  label: B3 ISIN API
  slug: b3-isin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b3-exchange/openapi/b3-exchange-isin-openapi.json
- filename: b3-exchange-banco-b3-custody-openapi.json
  format: json
  label: Banco B3 APIs
  slug: b3-banco-b3-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b3-exchange/openapi/b3-exchange-banco-b3-custody-openapi.json
- filename: b3-exchange-insurance-claim-openapi.json
  format: json
  label: B3 Insurance (Seguros) APIs
  slug: b3-insurance-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b3-exchange/openapi/b3-exchange-insurance-claim-openapi.json
- filename: b3-exchange-auth-client-credentials-openapi.json
  format: json
  label: B3 Authentication APIs
  slug: b3-authentication-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b3-exchange/openapi/b3-exchange-auth-client-credentials-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: b3.com.br
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - microsoft
hosts:
- cert_expires: Feb 14 11:28:47 2027 GMT
  host: www.b3.com.br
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
- cert_expires: Feb 14 11:28:47 2027 GMT
  host: developers.b3.com.br
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: B3 (Brasil Bolsa Balcão) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for B3 (Brasil Bolsa Balcão), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: B3 (Brasil Bolsa Balcão)
provider_slug: b3-exchange
slug: b3-exchange-domain-security
source_filename: b3-exchange-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.b3.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:28:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.b3.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:28:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: b3.com.br\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/b3-exchange/security/b3-exchange-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Market Data
- Stocks
- Trading
- Exchange
- Derivatives
- Fixed Income
- Real-Time
- Reference Data
- Brazil
---
