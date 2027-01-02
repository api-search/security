---
api_specs:
- filename: enso-account-api-openapi.yml
  format: yaml
  label: Enso Account API
  slug: enso-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enso/openapi/enso-account-api-openapi.yml
- filename: enso-crosschain-api-openapi.yml
  format: yaml
  label: Enso Crosschain API
  slug: enso-crosschain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enso/openapi/enso-crosschain-api-openapi.yml
- filename: enso-defi-api-openapi.yml
  format: yaml
  label: Enso De Fi API
  slug: enso-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enso/openapi/enso-defi-api-openapi.yml
- filename: enso-defi-shortcuts-api-openapi.yml
  format: yaml
  label: Enso DeFi Shortcuts API
  slug: enso-defi-shortcuts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enso/openapi/enso-defi-shortcuts-api-openapi.yml
- filename: enso-integration-api-openapi.yml
  format: yaml
  label: Enso Integration API
  slug: enso-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enso/openapi/enso-integration-api-openapi.yml
- filename: enso-tokens-api-openapi.yml
  format: yaml
  label: Enso Tokens API
  slug: enso-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enso/openapi/enso-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: enso.build
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 15:04:50 2027 GMT
  host: enso.build
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 08:32:03 2027 GMT
  host: docs.enso.build
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 01:30:00 2027 GMT
  host: api.enso.build
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Enso Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enso, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Enso
provider_slug: enso
slug: enso-domain-security
source_filename: enso-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: enso.build\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 15:04:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.enso.build\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:32:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.enso.build\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:30:00 2027 GMT\n  hsts: null\ndomains:\n- domain: enso.build\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enso/security/enso-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Web3
- DeFi
- Blockchain
- Cross-Chain
- Smart Contracts
- Transaction Routing
- Web3 Infrastructure
- Onchain
- Cryptocurrency
---
