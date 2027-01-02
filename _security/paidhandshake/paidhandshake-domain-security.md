---
api_specs:
- filename: paidhandshake-capabilities-api-openapi.yml
  format: yaml
  label: PaidHandshake Exchange Capabilities API
  slug: paidhandshake-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidhandshake/openapi/paidhandshake-capabilities-api-openapi.yml
- filename: paidhandshake-checkout-api-openapi.yml
  format: yaml
  label: PaidHandshake Exchange Checkout API
  slug: paidhandshake-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidhandshake/openapi/paidhandshake-checkout-api-openapi.yml
- filename: paidhandshake-inventory-api-openapi.yml
  format: yaml
  label: PaidHandshake Exchange Inventory API
  slug: paidhandshake-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidhandshake/openapi/paidhandshake-inventory-api-openapi.yml
- filename: paidhandshake-machine-api-openapi.yml
  format: yaml
  label: PaidHandshake Exchange Machine API
  slug: paidhandshake-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidhandshake/openapi/paidhandshake-machine-api-openapi.yml
- filename: paidhandshake-proof-api-openapi.yml
  format: yaml
  label: PaidHandshake Exchange Proof API
  slug: paidhandshake-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidhandshake/openapi/paidhandshake-proof-api-openapi.yml
- filename: paidhandshake-quote-api-openapi.yml
  format: yaml
  label: PaidHandshake Exchange Quote API
  slug: paidhandshake-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidhandshake/openapi/paidhandshake-quote-api-openapi.yml
- filename: paidhandshake-sample-api-openapi.yml
  format: yaml
  label: PaidHandshake Exchange Sample API
  slug: paidhandshake-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidhandshake/openapi/paidhandshake-sample-api-openapi.yml
- filename: paidhandshake-search-api-openapi.yml
  format: yaml
  label: PaidHandshake Exchange Search API
  slug: paidhandshake-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidhandshake/openapi/paidhandshake-search-api-openapi.yml
- filename: paidhandshake-well-known-api-openapi.yml
  format: yaml
  label: PaidHandshake Exchange .well Known API
  slug: paidhandshake-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidhandshake/openapi/paidhandshake-well-known-api-openapi.yml
- filename: paidhandshake-x402-api-openapi.yml
  format: yaml
  label: PaidHandshake Exchange X402 API
  slug: paidhandshake-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidhandshake/openapi/paidhandshake-x402-api-openapi.yml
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
  domain: paidhandshake.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  2 23:59:59 2027 GMT
  host: paidhandshake.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PaidHandshake Exchange Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PaidHandshake Exchange, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PaidHandshake Exchange
provider_slug: paidhandshake
slug: paidhandshake-domain-security
source_filename: paidhandshake-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paidhandshake.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: paidhandshake.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paidhandshake/security/paidhandshake-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Marketplace
- Data
- Automation
---
