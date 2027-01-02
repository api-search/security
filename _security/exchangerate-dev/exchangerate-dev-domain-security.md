---
api_specs:
- filename: exchangerate-dev-account-api-openapi.yml
  format: yaml
  label: exchangerate-dev Account API
  slug: exchangerate-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-account-api-openapi.yml
- filename: exchangerate-dev-consent-api-openapi.yml
  format: yaml
  label: exchangerate-dev Consent API
  slug: exchangerate-dev-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-consent-api-openapi.yml
- filename: exchangerate-dev-convert-api-openapi.yml
  format: yaml
  label: exchangerate-dev Convert API
  slug: exchangerate-dev-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-convert-api-openapi.yml
- filename: exchangerate-dev-currencies-api-openapi.yml
  format: yaml
  label: exchangerate-dev Currencies API
  slug: exchangerate-dev-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-currencies-api-openapi.yml
- filename: exchangerate-dev-exchangerate-dev-api-openapi.yml
  format: yaml
  label: exchangerate-dev Exchangerate.dev API
  slug: exchangerate-dev-exchangerate-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-exchangerate-dev-api-openapi.yml
- filename: exchangerate-dev-health-api-openapi.yml
  format: yaml
  label: exchangerate-dev Health API
  slug: exchangerate-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-health-api-openapi.yml
- filename: exchangerate-dev-indices-api-openapi.yml
  format: yaml
  label: exchangerate-dev Indices API
  slug: exchangerate-dev-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-indices-api-openapi.yml
- filename: exchangerate-dev-keys-api-openapi.yml
  format: yaml
  label: exchangerate-dev Keys API
  slug: exchangerate-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-keys-api-openapi.yml
- filename: exchangerate-dev-latest-api-openapi.yml
  format: yaml
  label: exchangerate-dev Latest API
  slug: exchangerate-dev-latest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-latest-api-openapi.yml
- filename: exchangerate-dev-official-api-openapi.yml
  format: yaml
  label: exchangerate-dev Official API
  slug: exchangerate-dev-official-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-official-api-openapi.yml
- filename: exchangerate-dev-range-api-openapi.yml
  format: yaml
  label: exchangerate-dev Range API
  slug: exchangerate-dev-range-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-range-api-openapi.yml
- filename: exchangerate-dev-rate-api-openapi.yml
  format: yaml
  label: exchangerate-dev Rate API
  slug: exchangerate-dev-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-rate-api-openapi.yml
- filename: exchangerate-dev-status-api-openapi.yml
  format: yaml
  label: exchangerate-dev Status API
  slug: exchangerate-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-status-api-openapi.yml
- filename: exchangerate-dev-webhooks-api-openapi.yml
  format: yaml
  label: exchangerate-dev Webhooks API
  slug: exchangerate-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-webhooks-api-openapi.yml
- filename: exchangerate-dev-time-series-api-openapi.yml
  format: yaml
  label: exchangerate-dev Time Series API
  slug: exchangerate-dev-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-dev/openapi/exchangerate-dev-time-series-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: exchangerate.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 18:06:14 2027 GMT
  host: exchangerate.dev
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
- cert_expires: Jan 20 18:06:14 2027 GMT
  host: api.exchangerate.dev
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: exchangerate-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for exchangerate-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: exchangerate-dev
provider_slug: exchangerate-dev
slug: exchangerate-dev-domain-security
source_filename: exchangerate-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exchangerate.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:06:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.exchangerate.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:06:14 2027 GMT\n  hsts: null\ndomains:\n- domain: exchangerate.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exchangerate-dev/security/exchangerate-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Currency
- Exchange Rates
---
