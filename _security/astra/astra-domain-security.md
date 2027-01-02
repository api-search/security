---
api_specs:
- filename: astra-accounts-api-openapi.yml
  format: yaml
  label: Astra Accounts API
  slug: astra-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-accounts-api-openapi.yml
- filename: astra-authorization-api-openapi.yml
  format: yaml
  label: Astra Authorization API
  slug: astra-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-authorization-api-openapi.yml
- filename: astra-cards-api-openapi.yml
  format: yaml
  label: Astra Cards API
  slug: astra-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-cards-api-openapi.yml
- filename: astra-instant-payment-eligibility-api-openapi.yml
  format: yaml
  label: Astra Instant Payment Eligibility API
  slug: astra-instant-payment-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-instant-payment-eligibility-api-openapi.yml
- filename: astra-payment-instruments-api-openapi.yml
  format: yaml
  label: Astra Payment Instruments API
  slug: astra-payment-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-payment-instruments-api-openapi.yml
- filename: astra-routines-api-openapi.yml
  format: yaml
  label: Astra Routines API
  slug: astra-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-routines-api-openapi.yml
- filename: astra-transfers-api-openapi.yml
  format: yaml
  label: Astra Transfers API
  slug: astra-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-transfers-api-openapi.yml
- filename: astra-user-api-openapi.yml
  format: yaml
  label: Astra User API
  slug: astra-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-user-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: astrafi.com
  spf: false
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: astra.finance
  spf: true
hosts:
- cert_expires: Feb  8 21:00:49 2027 GMT
  host: astrafi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 14 19:48:07 2027 GMT
  host: docs.astra.finance
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  2 05:18:52 2027 GMT
  host: api.astra.finance
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Astra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Astra, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Astra
provider_slug: astra
slug: astra-domain-security
source_filename: astra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: astrafi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:00:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.astra.finance\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 19:48:07 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.astra.finance\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 05:18:52 2027 GMT\n  hsts: null\ndomains:\n- domain: astrafi.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n- domain: astra.finance\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astra/security/astra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Fintech
- Money Movement
- ACH
- Instant Payments
- Bank Transfers
- Disbursements
---
