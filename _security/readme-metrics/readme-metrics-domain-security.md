---
api_specs:
- filename: readme-metrics-api-registry-api-openapi.yml
  format: yaml
  label: ReadMe Metrics Api Registry API
  slug: readme-metrics-api-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readme-metrics/openapi/readme-metrics-api-registry-api-openapi.yml
- filename: readme-metrics-api-specification-api-openapi.yml
  format: yaml
  label: ReadMe Metrics Api Specification API
  slug: readme-metrics-api-specification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readme-metrics/openapi/readme-metrics-api-specification-api-openapi.yml
- filename: readme-metrics-changelogs-api-openapi.yml
  format: yaml
  label: ReadMe Metrics Changelogs API
  slug: readme-metrics-changelogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readme-metrics/openapi/readme-metrics-changelogs-api-openapi.yml
- filename: readme-metrics-docs-api-openapi.yml
  format: yaml
  label: ReadMe Metrics Docs API
  slug: readme-metrics-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readme-metrics/openapi/readme-metrics-docs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 18:57:03 2027 GMT
  host: readme.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 10:19:41 2027 GMT
  host: docs.readme.com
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
- cert_expires: Mar  9 22:57:50 2027 GMT
  host: dash.readme.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ReadMe Metrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReadMe Metrics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ReadMe Metrics
provider_slug: readme-metrics
slug: readme-metrics-domain-security
source_filename: readme-metrics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: readme.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 18:57:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.readme.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 10:19:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dash.readme.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:57:50 2027 GMT\n  hsts: null\ndomains:\n- domain: readme.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog;\
  \ cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/readme-metrics/security/readme-metrics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Analytics
- API Documentation
- API Logs
- API Metrics
- API Usage
- Developer Experience
- Developer Hubs
---
