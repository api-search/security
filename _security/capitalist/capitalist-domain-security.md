---
api_specs:
- filename: capitalist-capitalist-payments-api-api-openapi.yml
  format: yaml
  label: Capitalist Payments API (v1, deprecated)
  slug: capitalist-capitalist-payments-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capitalist/openapi/capitalist-capitalist-payments-api-api-openapi.yml
- filename: capitalist-account-api-openapi.yml
  format: yaml
  label: Capitalist Account API
  slug: capitalist-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capitalist/openapi/capitalist-account-api-openapi.yml
- filename: capitalist-exchange-api-openapi.yml
  format: yaml
  label: Capitalist Exchange API
  slug: capitalist-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capitalist/openapi/capitalist-exchange-api-openapi.yml
- filename: capitalist-payment-api-openapi.yml
  format: yaml
  label: Capitalist Payment API
  slug: capitalist-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capitalist/openapi/capitalist-payment-api-openapi.yml
- filename: capitalist-rate-api-openapi.yml
  format: yaml
  label: Capitalist Rate API
  slug: capitalist-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capitalist/openapi/capitalist-rate-api-openapi.yml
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
  domain: capitalist.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 16:14:52 2027 GMT
  host: capitalist.net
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
- cert_expires: Mar  1 16:14:52 2027 GMT
  host: api.capitalist.net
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
- cert_expires: Mar  1 16:14:52 2027 GMT
  host: api2.capitalist.net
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
name: Capitalist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capitalist, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Capitalist
provider_slug: capitalist
slug: capitalist-domain-security
source_filename: capitalist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: capitalist.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 16:14:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.capitalist.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 16:14:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api2.capitalist.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 16:14:52 2027 GMT\n  hsts: null\ndomains:\n- domain: capitalist.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capitalist/security/capitalist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Bulk Payouts
- Cryptocurrency
- Finance
- Mass Payments
- Payment Platform
- Payments
- Payouts
- Remittances
---
