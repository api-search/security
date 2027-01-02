---
api_specs:
- filename: dflow-admin-api-openapi.yml
  format: yaml
  label: DFlow Admin API
  slug: dflow-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dflow/openapi/dflow-admin-api-openapi.yml
- filename: dflow-intent-api-openapi.yml
  format: yaml
  label: DFlow Intent API
  slug: dflow-intent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dflow/openapi/dflow-intent-api-openapi.yml
- filename: dflow-order-api-openapi.yml
  format: yaml
  label: DFlow Order API
  slug: dflow-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dflow/openapi/dflow-order-api-openapi.yml
- filename: dflow-prediction-market-api-openapi.yml
  format: yaml
  label: DFlow Prediction Market API
  slug: dflow-prediction-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dflow/openapi/dflow-prediction-market-api-openapi.yml
- filename: dflow-swap-api-openapi.yml
  format: yaml
  label: DFlow Swap API
  slug: dflow-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dflow/openapi/dflow-swap-api-openapi.yml
- filename: dflow-tokens-api-openapi.yml
  format: yaml
  label: DFlow Tokens API
  slug: dflow-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dflow/openapi/dflow-tokens-api-openapi.yml
- filename: dflow-venues-api-openapi.yml
  format: yaml
  label: DFlow Venues API
  slug: dflow-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dflow/openapi/dflow-venues-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/54403714"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dflow.net
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar 11 06:43:48 2027 GMT
  host: dflow.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 05:09:15 2027 GMT
  host: pond.dflow.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  1 23:59:59 2027 GMT
  host: quote-api.dflow.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DFlow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DFlow
provider_slug: dflow
slug: dflow-domain-security
source_filename: dflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dflow.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 06:43:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pond.dflow.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:09:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: quote-api.dflow.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dflow.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/54403714\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dflow/security/dflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Web3
- Solana
- Trading API
- DeFi
- DEX Aggregator
- Token Swap
- Blockchain
- MEV Protection
- Prediction Markets
- Real-Time
- Cryptocurrency
---
