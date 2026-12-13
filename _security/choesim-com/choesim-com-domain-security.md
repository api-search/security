---
api_specs:
- filename: choesim-com-account-api-openapi.yml
  format: yaml
  label: ChoEsim Account API
  slug: choesim-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-account-api-openapi.yml
- filename: choesim-com-catalogue-api-openapi.yml
  format: yaml
  label: ChoEsim Catalogue API
  slug: choesim-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-catalogue-api-openapi.yml
- filename: choesim-com-esims-api-openapi.yml
  format: yaml
  label: ChoEsim E SIMs API
  slug: choesim-com-esims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-esims-api-openapi.yml
- filename: choesim-com-events-and-webhooks-api-openapi.yml
  format: yaml
  label: ChoEsim Events and webhooks API
  slug: choesim-com-events-and-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-events-and-webhooks-api-openapi.yml
- filename: choesim-com-orders-api-openapi.yml
  format: yaml
  label: ChoEsim Orders API
  slug: choesim-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-orders-api-openapi.yml
- filename: choesim-com-sandbox-api-openapi.yml
  format: yaml
  label: ChoEsim Sandbox API
  slug: choesim-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-sandbox-api-openapi.yml
- filename: choesim-com-wallet-api-openapi.yml
  format: yaml
  label: ChoEsim Wallet API
  slug: choesim-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choesim-com/openapi/choesim-com-wallet-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: choesim.com
  spf: true
hosts:
- cert_expires: Jan 12 07:55:18 2027 GMT
  host: choesim.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ChoEsim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChoEsim, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ChoEsim
provider_slug: choesim-com
slug: choesim-com-domain-security
source_filename: choesim-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: choesim.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 07:55:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: choesim.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/choesim-com/security/choesim-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- eSIM
- Travel
- Wholesale
- Partners
---
