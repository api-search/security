---
api_specs:
- filename: pure-execution-api-openapi.yml
  format: yaml
  label: Pure Execution API
  slug: pure-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-execution-api-openapi.yml
- filename: pure-inventory-api-openapi.yml
  format: yaml
  label: Pure Inventory API
  slug: pure-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-inventory-api-openapi.yml
- filename: pure-listings-api-openapi.yml
  format: yaml
  label: Pure Listings API
  slug: pure-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-listings-api-openapi.yml
- filename: pure-listings-legacy-api-openapi.yml
  format: yaml
  label: Pure Listings (Legacy) API
  slug: pure-listings-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-listings-legacy-api-openapi.yml
- filename: pure-marketplace-api-openapi.yml
  format: yaml
  label: Pure Marketplace API
  slug: pure-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-marketplace-api-openapi.yml
- filename: pure-offers-api-openapi.yml
  format: yaml
  label: Pure Offers API
  slug: pure-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-offers-api-openapi.yml
- filename: pure-offers-legacy-api-openapi.yml
  format: yaml
  label: Pure Offers (Legacy) API
  slug: pure-offers-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-offers-legacy-api-openapi.yml
- filename: pure-orders-api-openapi.yml
  format: yaml
  label: Pure Orders API
  slug: pure-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-orders-api-openapi.yml
- filename: pure-organization-api-openapi.yml
  format: yaml
  label: Pure Organization API
  slug: pure-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-organization-api-openapi.yml
- filename: pure-products-api-openapi.yml
  format: yaml
  label: Pure Products API
  slug: pure-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-products-api-openapi.yml
- filename: pure-products-legacy-api-openapi.yml
  format: yaml
  label: Pure Products (Legacy) API
  slug: pure-products-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-products-legacy-api-openapi.yml
- filename: pure-root-api-openapi.yml
  format: yaml
  label: Pure Root API
  slug: pure-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-root-api-openapi.yml
- filename: pure-vault-api-openapi.yml
  format: yaml
  label: Pure Vault API
  slug: pure-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-vault-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: collectpure.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 23 21:31:38 2027 GMT
  host: www.collectpure.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pure Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pure, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pure
provider_slug: pure
slug: pure-domain-security
source_filename: pure-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.collectpure.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 21:31:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: collectpure.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pure/security/pure-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Precious Metals
- Marketplace
- Bullion
- Coins
- Trading
- Commerce
- Vault
---
