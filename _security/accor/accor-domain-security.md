---
api_specs:
- filename: accor-businessoffers-api-openapi.yml
  format: yaml
  label: Accor Businessoffers API
  slug: accor-businessoffers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-businessoffers-api-openapi.yml
- filename: accor-catalog-api-openapi.yml
  format: yaml
  label: Accor Catalog API
  slug: accor-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-catalog-api-openapi.yml
- filename: accor-contracts-api-openapi.yml
  format: yaml
  label: Accor Contracts API
  slug: accor-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-contracts-api-openapi.yml
- filename: accor-customer-api-openapi.yml
  format: yaml
  label: Accor Customer API
  slug: accor-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-customer-api-openapi.yml
- filename: accor-hotel-interface-api-openapi.yml
  format: yaml
  label: Accor Hotel Interface API
  slug: accor-hotel-interface-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-hotel-interface-api-openapi.yml
- filename: accor-loyalty-api-openapi.yml
  format: yaml
  label: Accor Loyalty API
  slug: accor-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-loyalty-api-openapi.yml
- filename: accor-payment-api-openapi.yml
  format: yaml
  label: Accor Payment API
  slug: accor-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-payment-api-openapi.yml
- filename: accor-private-publication-check-api-openapi.yml
  format: yaml
  label: Accor Private Publication Check API
  slug: accor-private-publication-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-private-publication-check-api-openapi.yml
- filename: accor-referentials-api-openapi.yml
  format: yaml
  label: Accor Referentials API
  slug: accor-referentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-referentials-api-openapi.yml
- filename: accor-secure-api-openapi.yml
  format: yaml
  label: Accor Secure API
  slug: accor-secure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-secure-api-openapi.yml
- filename: accor-test-travel-concierge-new-api-openapi.yml
  format: yaml
  label: Accor Test Travel Concierge New API
  slug: accor-test-travel-concierge-new-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-test-travel-concierge-new-api-openapi.yml
- filename: accor-wallet-api-openapi.yml
  format: yaml
  label: Accor Wallet API
  slug: accor-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-wallet-api-openapi.yml
- filename: accor-health-check-api-openapi.yml
  format: yaml
  label: Accor Health Check API
  slug: accor-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accor/openapi/accor-health-check-api-openapi.yml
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
  domain: accor.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - stripe
hosts:
- cert_expires: Feb 23 19:59:16 2027 GMT
  host: accor.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 12:42:21 2027 GMT
  host: developer.accor.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 15:44:43 2027 GMT
  host: api.accor.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Accor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Accor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Accor
provider_slug: accor
slug: accor-domain-security
source_filename: accor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: accor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 19:59:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.accor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:42:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.accor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 15:44:43 2027 GMT\n  hsts: null\ndomains:\n- domain: accor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/accor/security/accor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hospitality
- Travel
- Hotels
- Technology
---
