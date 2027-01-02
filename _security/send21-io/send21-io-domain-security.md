---
api_specs:
- filename: send21-io-account-api-openapi.yml
  format: yaml
  label: send21-io Account API
  slug: send21-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-account-api-openapi.yml
- filename: send21-io-auth-api-openapi.yml
  format: yaml
  label: send21-io Auth API
  slug: send21-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-auth-api-openapi.yml
- filename: send21-io-checkout-api-openapi.yml
  format: yaml
  label: send21-io Checkout API
  slug: send21-io-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-checkout-api-openapi.yml
- filename: send21-io-demo-api-openapi.yml
  format: yaml
  label: send21-io Demo API
  slug: send21-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-demo-api-openapi.yml
- filename: send21-io-drafts-api-openapi.yml
  format: yaml
  label: send21-io Drafts API
  slug: send21-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-drafts-api-openapi.yml
- filename: send21-io-fees-api-openapi.yml
  format: yaml
  label: send21-io Fees API
  slug: send21-io-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-fees-api-openapi.yml
- filename: send21-io-rates-api-openapi.yml
  format: yaml
  label: send21-io Rates API
  slug: send21-io-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-rates-api-openapi.yml
- filename: send21-io-recurringtemplates-api-openapi.yml
  format: yaml
  label: send21-io Recurring Templates API
  slug: send21-io-recurringtemplates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-recurringtemplates-api-openapi.yml
- filename: send21-io-suggestions-api-openapi.yml
  format: yaml
  label: send21-io Suggestions API
  slug: send21-io-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-suggestions-api-openapi.yml
- filename: send21-io-webhooks-api-openapi.yml
  format: yaml
  label: send21-io Webhooks API
  slug: send21-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-webhooks-api-openapi.yml
- filename: send21-io-address-book-api-openapi.yml
  format: yaml
  label: send21-io Address Book API
  slug: send21-io-address-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-address-book-api-openapi.yml
- filename: send21-io-api-keys-api-openapi.yml
  format: yaml
  label: send21-io API Keys API
  slug: send21-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-api-keys-api-openapi.yml
- filename: send21-io-payment-requests-api-openapi.yml
  format: yaml
  label: send21-io Payment Requests API
  slug: send21-io-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send21-io/openapi/send21-io-payment-requests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: send21.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 04:20:26 2027 GMT
  host: send21.io
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: send21-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for send21-io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: send21-io
provider_slug: send21-io
slug: send21-io-domain-security
source_filename: send21-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: send21.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 04:20:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: send21.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/send21-io/security/send21-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Cryptocurrency
- Non-custodial
- Artificial Intelligence
---
