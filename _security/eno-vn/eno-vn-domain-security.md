---
api_specs:
- filename: eno-vn-ads-api-openapi.yml
  format: yaml
  label: eno.vn Ads API
  slug: eno-vn-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-ads-api-openapi.yml
- filename: eno-vn-analytics-api-openapi.yml
  format: yaml
  label: eno.vn Analytics API
  slug: eno-vn-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-analytics-api-openapi.yml
- filename: eno-vn-listings-api-openapi.yml
  format: yaml
  label: eno.vn Listings API
  slug: eno-vn-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-listings-api-openapi.yml
- filename: eno-vn-media-api-openapi.yml
  format: yaml
  label: eno.vn Media API
  slug: eno-vn-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-media-api-openapi.yml
- filename: eno-vn-oauth-api-openapi.yml
  format: yaml
  label: eno.vn OAuth API
  slug: eno-vn-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-oauth-api-openapi.yml
- filename: eno-vn-sandbox-api-openapi.yml
  format: yaml
  label: eno.vn Sandbox API
  slug: eno-vn-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-sandbox-api-openapi.yml
- filename: eno-vn-shop-api-openapi.yml
  format: yaml
  label: eno.vn Shop API
  slug: eno-vn-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-shop-api-openapi.yml
- filename: eno-vn-status-api-openapi.yml
  format: yaml
  label: eno.vn Status API
  slug: eno-vn-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-status-api-openapi.yml
- filename: eno-vn-webhooks-api-openapi.yml
  format: yaml
  label: eno.vn Webhooks API
  slug: eno-vn-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eno-vn/openapi/eno-vn-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-19'
    index:
    - alpn:
      - h2
      - h3
      target: eno.vn
    published: true
  dnssec: true
  dnssec_validated: true
  domain: eno.vn
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
  - postman
hosts:
- cert_expires: Jan 21 11:09:14 2027 GMT
  host: eno.vn
  hsts: true
  hsts_max_age: 31536000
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
name: eno.vn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for eno.vn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: eno.vn
provider_slug: eno-vn
slug: eno-vn-domain-security
source_filename: eno-vn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eno.vn\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 11:09:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: eno.vn\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: true\n    index:\n    - target: eno.vn\n      alpn:\n      - h2\n\
  \      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/eno-vn/security/eno-vn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Marketplace
- Classifieds
- Vietnam
- Expat
---
