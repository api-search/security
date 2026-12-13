---
api_specs:
- filename: dailypayinc-accounts-api-openapi.yml
  format: yaml
  label: Dailypayinc Accounts API
  slug: dailypayinc-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-accounts-api-openapi.yml
- filename: dailypayinc-card-tokenization-api-openapi.yml
  format: yaml
  label: Dailypayinc Card Tokenization API
  slug: dailypayinc-card-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-card-tokenization-api-openapi.yml
- filename: dailypayinc-health-api-openapi.yml
  format: yaml
  label: Dailypayinc Health API
  slug: dailypayinc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-health-api-openapi.yml
- filename: dailypayinc-jobs-api-openapi.yml
  format: yaml
  label: Dailypayinc Jobs API
  slug: dailypayinc-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-jobs-api-openapi.yml
- filename: dailypayinc-organizations-api-openapi.yml
  format: yaml
  label: Dailypayinc Organizations API
  slug: dailypayinc-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-organizations-api-openapi.yml
- filename: dailypayinc-paychecks-api-openapi.yml
  format: yaml
  label: Dailypayinc Paychecks API
  slug: dailypayinc-paychecks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-paychecks-api-openapi.yml
- filename: dailypayinc-people-api-openapi.yml
  format: yaml
  label: Dailypayinc People API
  slug: dailypayinc-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-people-api-openapi.yml
- filename: dailypayinc-transfers-api-openapi.yml
  format: yaml
  label: Dailypayinc Transfers API
  slug: dailypayinc-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-transfers-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: equityzen.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: dailypay.com
  spf: true
hosts:
- cert_expires: Jun 13 23:59:59 2027 GMT
  host: equityzen.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  1 14:12:58 2027 GMT
  host: developer.dailypay.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: api.dailypay.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dailypayinc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dailypayinc, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dailypayinc
provider_slug: dailypayinc
slug: dailypayinc-domain-security
source_filename: dailypayinc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: equityzen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 23:59:59 2027 GMT\n  hsts: null\n- host: developer.dailypay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 14:12:58 2027 GMT\n  hsts: false\n- host: api.dailypay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: equityzen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n- domain: dailypay.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dailypayinc/security/dailypayinc-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
