---
api_specs:
- filename: sfcompute-account-api-openapi.yml
  format: yaml
  label: SF Compute Account API
  slug: sfcompute-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfcompute/openapi/sfcompute-account-api-openapi.yml
- filename: sfcompute-balance-api-openapi.yml
  format: yaml
  label: SF Compute Balance API
  slug: sfcompute-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfcompute/openapi/sfcompute-balance-api-openapi.yml
- filename: sfcompute-clusters-api-openapi.yml
  format: yaml
  label: SF Compute Clusters API
  slug: sfcompute-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfcompute/openapi/sfcompute-clusters-api-openapi.yml
- filename: sfcompute-contracts-api-openapi.yml
  format: yaml
  label: SF Compute Contracts API
  slug: sfcompute-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfcompute/openapi/sfcompute-contracts-api-openapi.yml
- filename: sfcompute-nodes-api-openapi.yml
  format: yaml
  label: SF Compute Nodes API
  slug: sfcompute-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfcompute/openapi/sfcompute-nodes-api-openapi.yml
- filename: sfcompute-orders-api-openapi.yml
  format: yaml
  label: SF Compute Orders API
  slug: sfcompute-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfcompute/openapi/sfcompute-orders-api-openapi.yml
- filename: sfcompute-prices-api-openapi.yml
  format: yaml
  label: SF Compute Prices API
  slug: sfcompute-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfcompute/openapi/sfcompute-prices-api-openapi.yml
- filename: sfcompute-images-api-openapi.yml
  format: yaml
  label: SF Compute Images API
  slug: sfcompute-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfcompute/openapi/sfcompute-images-api-openapi.yml
- filename: sfcompute-money-api-openapi.yml
  format: yaml
  label: SF Compute Money API
  slug: sfcompute-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfcompute/openapi/sfcompute-money-api-openapi.yml
- filename: sfcompute-vms-api-openapi.yml
  format: yaml
  label: SF Compute V Ms API
  slug: sfcompute-vms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfcompute/openapi/sfcompute-vms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sfcompute.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - google
  - notion
  - openai
  - slack
hosts:
- cert_expires: Feb 25 20:18:45 2027 GMT
  host: sfcompute.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 08:09:16 2027 GMT
  host: docs.sfcompute.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: api.sfcompute.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SF Compute Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SF Compute, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SF Compute
provider_slug: sfcompute
slug: sfcompute-domain-security
source_filename: sfcompute-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sfcompute.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 20:18:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sfcompute.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 08:09:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sfcompute.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sfcompute.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - google\n  - notion\n  - openai\n  - slack\n  mx: 5\n \
  \ null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sfcompute/security/sfcompute-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- GPU
- Compute
- Marketplace
- H100
- Spot Pricing
---
