---
api_specs:
- filename: celcoin-annotationcompetencecalendar-api-openapi.yml
  format: yaml
  label: Celcoin AnnotationCompetenceCalendar API
  slug: celcoin-annotationcompetencecalendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-annotationcompetencecalendar-api-openapi.yml
- filename: celcoin-bankcorrespondentagent-api-openapi.yml
  format: yaml
  label: Celcoin BankCorrespondentAgent API
  slug: celcoin-bankcorrespondentagent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-bankcorrespondentagent-api-openapi.yml
- filename: celcoin-consignee-api-openapi.yml
  format: yaml
  label: Celcoin Consignee API
  slug: celcoin-consignee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-consignee-api-openapi.yml
- filename: celcoin-files-api-openapi.yml
  format: yaml
  label: Celcoin Files API
  slug: celcoin-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-files-api-openapi.yml
- filename: celcoin-guarantee-api-openapi.yml
  format: yaml
  label: Celcoin Guarantee API
  slug: celcoin-guarantee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-guarantee-api-openapi.yml
- filename: celcoin-legacyguarantee-api-openapi.yml
  format: yaml
  label: Celcoin LegacyGuarantee API
  slug: celcoin-legacyguarantee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-legacyguarantee-api-openapi.yml
- filename: celcoin-legalperson-api-openapi.yml
  format: yaml
  label: Celcoin LegalPerson API
  slug: celcoin-legalperson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-legalperson-api-openapi.yml
- filename: celcoin-naturalperson-api-openapi.yml
  format: yaml
  label: Celcoin NaturalPerson API
  slug: celcoin-naturalperson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-naturalperson-api-openapi.yml
- filename: celcoin-proposal-api-openapi.yml
  format: yaml
  label: Celcoin Proposal API
  slug: celcoin-proposal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-proposal-api-openapi.yml
- filename: celcoin-settlement-api-openapi.yml
  format: yaml
  label: Celcoin Settlement API
  slug: celcoin-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-settlement-api-openapi.yml
- filename: celcoin-taggingjourney-api-openapi.yml
  format: yaml
  label: Celcoin TaggingJourney API
  slug: celcoin-taggingjourney-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-taggingjourney-api-openapi.yml
- filename: celcoin-outstanding-balance-api-openapi.yml
  format: yaml
  label: Celcoin Outstanding Balance API
  slug: celcoin-outstanding-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-outstanding-balance-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: celcoin.com.br
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - globalsign
  - google
  - microsoft
  - openai
  - postman
  - slack
hosts:
- cert_expires: Feb 19 19:51:56 2027 GMT
  host: www.celcoin.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 00:32:02 2027 GMT
  host: developers.celcoin.com.br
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
- cert_expires: Jan 27 23:10:11 2027 GMT
  host: api.openfinance.celcoin.com.br
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Celcoin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Celcoin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Celcoin
provider_slug: celcoin
slug: celcoin-domain-security
source_filename: celcoin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.celcoin.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 19:51:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.celcoin.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 00:32:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.openfinance.celcoin.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 27 23:10:11 2027 GMT\n  hsts: null\ndomains:\n- domain: celcoin.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - globalsign\n\
  \  - google\n  - microsoft\n  - openai\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/celcoin/security/celcoin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Banking as a Service
- Pix
- Boleto
- TED
- Bill Payments
- Prepaid Cards
- Digital Accounts
- Open Banking
- Open Finance
- Credit
- Fintech
- Brazil
- Financial Infrastructure
---
