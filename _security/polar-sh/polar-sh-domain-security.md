---
api_specs:
- filename: polar-sh-benefits-api-openapi.yml
  format: yaml
  label: Polar Benefits API
  slug: polar-sh-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-benefits-api-openapi.yml
- filename: polar-sh-checkouts-api-openapi.yml
  format: yaml
  label: Polar Checkouts API
  slug: polar-sh-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-checkouts-api-openapi.yml
- filename: polar-sh-customer-portal-api-openapi.yml
  format: yaml
  label: Polar Customer Portal API
  slug: polar-sh-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-customer-portal-api-openapi.yml
- filename: polar-sh-customers-api-openapi.yml
  format: yaml
  label: Polar Customers API
  slug: polar-sh-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-customers-api-openapi.yml
- filename: polar-sh-events-api-openapi.yml
  format: yaml
  label: Polar Events API
  slug: polar-sh-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-events-api-openapi.yml
- filename: polar-sh-license-keys-api-openapi.yml
  format: yaml
  label: Polar License Keys API
  slug: polar-sh-license-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-license-keys-api-openapi.yml
- filename: polar-sh-meters-api-openapi.yml
  format: yaml
  label: Polar Meters API
  slug: polar-sh-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-meters-api-openapi.yml
- filename: polar-sh-orders-api-openapi.yml
  format: yaml
  label: Polar Orders API
  slug: polar-sh-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-orders-api-openapi.yml
- filename: polar-sh-products-api-openapi.yml
  format: yaml
  label: Polar Products API
  slug: polar-sh-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-products-api-openapi.yml
- filename: polar-sh-subscriptions-api-openapi.yml
  format: yaml
  label: Polar Subscriptions API
  slug: polar-sh-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-subscriptions-api-openapi.yml
- filename: polar-sh-webhooks-api-openapi.yml
  format: yaml
  label: Polar Webhooks API
  slug: polar-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-webhooks-api-openapi.yml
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
  domain: polar.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb  9 19:08:10 2027 GMT
  host: polar.sh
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
- cert_expires: Jan 18 19:00:07 2027 GMT
  host: api.polar.sh
  hsts: null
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
- cert_expires: Jan 22 23:25:26 2027 GMT
  host: sandbox-api.polar.sh
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Polar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Polar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Polar
provider_slug: polar-sh
slug: polar-sh-domain-security
source_filename: polar-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polar.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:08:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.polar.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 19:00:07 2027 GMT\n  hsts: null\n- host: sandbox-api.polar.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:25:26 2027 GMT\n  hsts: null\ndomains:\n- domain: polar.sh\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n\
  \  - google\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polar-sh/security/polar-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Billing
- Payments
- Merchant of Record
- Monetization
- Subscription
- Usage-Based Billing
---
