---
api_specs:
- filename: rezdy-availability-api-openapi.yml
  format: yaml
  label: Rezdy Availability API
  slug: rezdy-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-availability-api-openapi.yml
- filename: rezdy-bookings-api-openapi.yml
  format: yaml
  label: Rezdy Bookings API
  slug: rezdy-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-bookings-api-openapi.yml
- filename: rezdy-categories-api-openapi.yml
  format: yaml
  label: Rezdy Categories API
  slug: rezdy-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-categories-api-openapi.yml
- filename: rezdy-companies-api-openapi.yml
  format: yaml
  label: Rezdy Companies API
  slug: rezdy-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-companies-api-openapi.yml
- filename: rezdy-manifest-api-openapi.yml
  format: yaml
  label: Rezdy Manifest API
  slug: rezdy-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-manifest-api-openapi.yml
- filename: rezdy-products-api-openapi.yml
  format: yaml
  label: Rezdy Products API
  slug: rezdy-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-products-api-openapi.yml
- filename: rezdy-resources-api-openapi.yml
  format: yaml
  label: Rezdy Resources API
  slug: rezdy-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-resources-api-openapi.yml
- filename: rezdy-vouchers-api-openapi.yml
  format: yaml
  label: Rezdy Vouchers API
  slug: rezdy-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-vouchers-api-openapi.yml
- filename: rezdy-supplier-api-openapi.yml
  format: yaml
  label: Rezdy Supplier API
  slug: rezdy-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-supplier-api-openapi.yml
- filename: rezdy-agent-api-openapi.yml
  format: yaml
  label: Rezdy Agent API
  slug: rezdy-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-agent-api-openapi.yml
- filename: rezdy-rezdyconnect-api-openapi.yml
  format: yaml
  label: RezdyConnect
  slug: rezdyconnect
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-rezdyconnect-api-openapi.yml
- filename: rezdy-webhooks-api-openapi.yml
  format: yaml
  label: Rezdy Webhooks
  slug: rezdy-webhooks
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-webhooks-api-openapi.yml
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
  domain: rezdy.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 13 16:51:01 2027 GMT
  host: rezdy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: developers.rezdy.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 05:18:53 2027 GMT
  host: api.rezdy.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rezdy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rezdy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rezdy
provider_slug: rezdy
slug: rezdy-domain-security
source_filename: rezdy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rezdy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 16:51:01 2027 GMT\n  hsts: false\n- host: developers.rezdy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: false\n- host: api.rezdy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 05:18:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rezdy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rezdy/security/rezdy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel
- Booking
- Software-as-a-Service
- Tourism
---
