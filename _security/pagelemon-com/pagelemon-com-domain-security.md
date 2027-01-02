---
api_specs:
- filename: pagelemon-com-account-api-openapi.yml
  format: yaml
  label: Page Lemon Account API
  slug: pagelemon-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-account-api-openapi.yml
- filename: pagelemon-com-automations-api-openapi.yml
  format: yaml
  label: Page Lemon Automations API
  slug: pagelemon-com-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-automations-api-openapi.yml
- filename: pagelemon-com-bookings-api-openapi.yml
  format: yaml
  label: Page Lemon Bookings API
  slug: pagelemon-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-bookings-api-openapi.yml
- filename: pagelemon-com-lists-api-openapi.yml
  format: yaml
  label: Page Lemon Lists API
  slug: pagelemon-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-lists-api-openapi.yml
- filename: pagelemon-com-pages-api-openapi.yml
  format: yaml
  label: Page Lemon Pages API
  slug: pagelemon-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-pages-api-openapi.yml
- filename: pagelemon-com-payments-api-openapi.yml
  format: yaml
  label: Page Lemon Payments API
  slug: pagelemon-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-payments-api-openapi.yml
- filename: pagelemon-com-platform-api-openapi.yml
  format: yaml
  label: Page Lemon Platform API
  slug: pagelemon-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-platform-api-openapi.yml
- filename: pagelemon-com-rules-api-openapi.yml
  format: yaml
  label: Page Lemon Rules API
  slug: pagelemon-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-rules-api-openapi.yml
- filename: pagelemon-com-sign-in-api-openapi.yml
  format: yaml
  label: Page Lemon Sign In API
  slug: pagelemon-com-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-sign-in-api-openapi.yml
- filename: pagelemon-com-views-api-openapi.yml
  format: yaml
  label: Page Lemon Views API
  slug: pagelemon-com-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-views-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pagelemon.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  8 21:39:33 2027 GMT
  host: pagelemon.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Mar  8 21:39:33 2027 GMT
  host: api.pagelemon.com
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
name: Page Lemon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Page Lemon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Page Lemon
provider_slug: pagelemon-com
slug: pagelemon-com-domain-security
source_filename: pagelemon-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pagelemon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 21:39:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.pagelemon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 21:39:33 2027 GMT\n  hsts: null\ndomains:\n- domain: pagelemon.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pagelemon-com/security/pagelemon-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Website Builder
- Booking
- Payments
- Integration
- Developers
---
