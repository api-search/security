---
api_specs:
- filename: sherweb-com-customercatalogs-api-openapi.yml
  format: yaml
  label: Sherweb Customer Catalogs API
  slug: sherweb-com-customercatalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-customercatalogs-api-openapi.yml
- filename: sherweb-com-customerplatforms-api-openapi.yml
  format: yaml
  label: Sherweb Customer Platforms API
  slug: sherweb-com-customerplatforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-customerplatforms-api-openapi.yml
- filename: sherweb-com-customers-api-openapi.yml
  format: yaml
  label: Sherweb Customers API
  slug: sherweb-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-customers-api-openapi.yml
- filename: sherweb-com-oidc-api-openapi.yml
  format: yaml
  label: Sherweb Oidc API
  slug: sherweb-com-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-oidc-api-openapi.yml
- filename: sherweb-com-orders-api-openapi.yml
  format: yaml
  label: Sherweb Orders API
  slug: sherweb-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-orders-api-openapi.yml
- filename: sherweb-com-payablecharges-api-openapi.yml
  format: yaml
  label: Sherweb Payable Charges API
  slug: sherweb-com-payablecharges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-payablecharges-api-openapi.yml
- filename: sherweb-com-platforms-api-openapi.yml
  format: yaml
  label: Sherweb Platforms API
  slug: sherweb-com-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-platforms-api-openapi.yml
- filename: sherweb-com-products-api-openapi.yml
  format: yaml
  label: Sherweb Products API
  slug: sherweb-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-products-api-openapi.yml
- filename: sherweb-com-receivablecharges-api-openapi.yml
  format: yaml
  label: Sherweb Receivable Charges API
  slug: sherweb-com-receivablecharges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-receivablecharges-api-openapi.yml
- filename: sherweb-com-subscriptions-api-openapi.yml
  format: yaml
  label: Sherweb Subscriptions API
  slug: sherweb-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-subscriptions-api-openapi.yml
- filename: sherweb-com-tracking-api-openapi.yml
  format: yaml
  label: Sherweb Tracking API
  slug: sherweb-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-tracking-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sherweb.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: sherweb.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 22:00:05 2027 GMT
  host: developers.sherweb.com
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
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: api.sherweb.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sherweb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sherweb, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Sherweb
provider_slug: sherweb-com
slug: sherweb-com-domain-security
source_filename: sherweb-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sherweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: developers.sherweb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:00:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sherweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sherweb.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sherweb-com/security/sherweb-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cloud Distribution
- Marketplace
- Managed Service Providers
- Professional Services
- Security Solutions
- Billing Automation
---
