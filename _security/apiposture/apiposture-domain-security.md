---
api_specs:
- filename: apiposture-account-api-openapi.yml
  format: yaml
  label: APIPosture Account API
  slug: apiposture-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-account-api-openapi.yml
- filename: apiposture-admin-api-openapi.yml
  format: yaml
  label: APIPosture Admin API
  slug: apiposture-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-admin-api-openapi.yml
- filename: apiposture-apiposture-api-openapi.yml
  format: yaml
  label: APIPosture Apiposture API
  slug: apiposture-apiposture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-apiposture-api-openapi.yml
- filename: apiposture-blagoculjak-api-openapi.yml
  format: yaml
  label: APIPosture Blagoculjak API
  slug: apiposture-blagoculjak-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-blagoculjak-api-openapi.yml
- filename: apiposture-cart-api-openapi.yml
  format: yaml
  label: APIPosture Cart API
  slug: apiposture-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-cart-api-openapi.yml
- filename: apiposture-finalize-order-api-openapi.yml
  format: yaml
  label: APIPosture Finalize Order API
  slug: apiposture-finalize-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-finalize-order-api-openapi.yml
- filename: apiposture-install-api-openapi.yml
  format: yaml
  label: APIPosture Install API
  slug: apiposture-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-install-api-openapi.yml
- filename: apiposture-installer-api-openapi.yml
  format: yaml
  label: APIPosture Installer API
  slug: apiposture-installer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-installer-api-openapi.yml
- filename: apiposture-merchant-api-openapi.yml
  format: yaml
  label: APIPosture Merchant API
  slug: apiposture-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-merchant-api-openapi.yml
- filename: apiposture-payment-intent-api-openapi.yml
  format: yaml
  label: APIPosture Payment Intent API
  slug: apiposture-payment-intent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-payment-intent-api-openapi.yml
- filename: apiposture-resources-api-openapi.yml
  format: yaml
  label: APIPosture Resources API
  slug: apiposture-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-resources-api-openapi.yml
- filename: apiposture-status-api-openapi.yml
  format: yaml
  label: APIPosture Status API
  slug: apiposture-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-status-api-openapi.yml
- filename: apiposture-transactions-api-openapi.yml
  format: yaml
  label: APIPosture Transactions API
  slug: apiposture-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-transactions-api-openapi.yml
- filename: apiposture-users-api-openapi.yml
  format: yaml
  label: APIPosture Users API
  slug: apiposture-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiposture/openapi/apiposture-users-api-openapi.yml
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
  domain: apiposture.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 16:09:24 2027 GMT
  host: apiposture.com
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
- cert_expires: Feb  7 16:09:24 2027 GMT
  host: www.apiposture.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: APIPosture Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APIPosture, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: APIPosture
provider_slug: apiposture
slug: apiposture-domain-security
source_filename: apiposture-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apiposture.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:09:24 2027 GMT\n  hsts: null\n- host: www.apiposture.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:09:24 2027 GMT\n  hsts: null\ndomains:\n- domain: apiposture.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apiposture/security/apiposture-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- API Security
- Compliance
- Automation
- DevOps
- Monitoring
---
