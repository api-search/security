---
api_specs:
- filename: opennode-charges-api-openapi.yml
  format: yaml
  label: OpenNode Charges API
  slug: opennode-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-charges-api-openapi.yml
- filename: opennode-withdrawals-api-openapi.yml
  format: yaml
  label: OpenNode Withdrawals API
  slug: opennode-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-withdrawals-api-openapi.yml
- filename: opennode-refunds-api-openapi.yml
  format: yaml
  label: OpenNode Refunds API
  slug: opennode-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-refunds-api-openapi.yml
- filename: opennode-account-api-openapi.yml
  format: yaml
  label: OpenNode Account API
  slug: opennode-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-account-api-openapi.yml
- filename: opennode-static-addresses-api-openapi.yml
  format: yaml
  label: OpenNode Static Addresses API
  slug: opennode-static-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-static-addresses-api-openapi.yml
- filename: opennode-account-api-openapi.yml
  format: yaml
  label: OpenNode Account API
  slug: opennode-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-account-api-openapi.yml
- filename: opennode-charges-api-openapi.yml
  format: yaml
  label: OpenNode Charges API
  slug: opennode-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-charges-api-openapi.yml
- filename: opennode-rates-api-openapi.yml
  format: yaml
  label: OpenNode Rates API
  slug: opennode-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-rates-api-openapi.yml
- filename: opennode-refunds-api-openapi.yml
  format: yaml
  label: OpenNode Refunds API
  slug: opennode-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-refunds-api-openapi.yml
- filename: opennode-static-addresses-api-openapi.yml
  format: yaml
  label: OpenNode Static Addresses API
  slug: opennode-static-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-static-addresses-api-openapi.yml
- filename: opennode-withdrawals-api-openapi.yml
  format: yaml
  label: OpenNode Withdrawals API
  slug: opennode-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-withdrawals-api-openapi.yml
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
  domain: opennode.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - slack
hosts:
- cert_expires: Jun 29 15:46:14 2027 GMT
  host: opennode.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 17:09:05 2027 GMT
  host: developers.opennode.com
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
- cert_expires: May 21 00:20:31 2027 GMT
  host: api.opennode.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenNode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenNode, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpenNode
provider_slug: opennode
slug: opennode-domain-security
source_filename: opennode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opennode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 15:46:14 2027 GMT\n  hsts: false\n- host: developers.opennode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:09:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.opennode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 00:20:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: opennode.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opennode/security/opennode-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Bitcoin
- Lightning Network
- Payments
- Payment Processing
- Cryptocurrency
- Fintech
- Webhook
- Invoicing
- Payouts
- LNURL
---
