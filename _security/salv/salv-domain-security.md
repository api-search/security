---
api_specs:
- filename: salv-alert-api-openapi.yml
  format: yaml
  label: Salv Alert API
  slug: salv-alert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-alert-api-openapi.yml
- filename: salv-alerts-api-openapi.yml
  format: yaml
  label: Salv Alerts API
  slug: salv-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-alerts-api-openapi.yml
- filename: salv-aml-api-openapi.yml
  format: yaml
  label: Salv Aml API
  slug: salv-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-aml-api-openapi.yml
- filename: salv-custom-list-record-api-openapi.yml
  format: yaml
  label: Salv Custom List Record API
  slug: salv-custom-list-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-custom-list-record-api-openapi.yml
- filename: salv-custom-list-usable-field-public-api-openapi.yml
  format: yaml
  label: Salv Custom List Usable Field Public API
  slug: salv-custom-list-usable-field-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-custom-list-usable-field-public-api-openapi.yml
- filename: salv-data-upload-api-openapi.yml
  format: yaml
  label: Salv Data Upload API
  slug: salv-data-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-data-upload-api-openapi.yml
- filename: salv-manual-alerts-api-openapi.yml
  format: yaml
  label: Salv Manual Alerts API
  slug: salv-manual-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-manual-alerts-api-openapi.yml
- filename: salv-monitoring-checks-api-openapi.yml
  format: yaml
  label: Salv Monitoring Checks API
  slug: salv-monitoring-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-monitoring-checks-api-openapi.yml
- filename: salv-note-api-openapi.yml
  format: yaml
  label: Salv Note API
  slug: salv-note-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-note-api-openapi.yml
- filename: salv-risk-api-openapi.yml
  format: yaml
  label: Salv Risk API
  slug: salv-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-risk-api-openapi.yml
- filename: salv-screening-alerts-api-openapi.yml
  format: yaml
  label: Salv Screening Alerts API
  slug: salv-screening-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-screening-alerts-api-openapi.yml
- filename: salv-screening-checks-api-openapi.yml
  format: yaml
  label: Salv Screening Checks API
  slug: salv-screening-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-screening-checks-api-openapi.yml
- filename: salv-screening-list-groups-api-openapi.yml
  format: yaml
  label: Salv Screening List Groups API
  slug: salv-screening-list-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-screening-list-groups-api-openapi.yml
- filename: salv-screening-searches-api-openapi.yml
  format: yaml
  label: Salv Screening Searches API
  slug: salv-screening-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-screening-searches-api-openapi.yml
- filename: salv-unresolved-alerts-api-openapi.yml
  format: yaml
  label: Salv Unresolved Alerts API
  slug: salv-unresolved-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salv/openapi/salv-unresolved-alerts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: salv.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb 24 08:30:42 2027 GMT
  host: salv.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 08:30:42 2027 GMT
  host: docs.salv.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 08:30:42 2027 GMT
  host: app.salv.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: Salv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Salv, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Salv
provider_slug: salv
slug: salv-domain-security
source_filename: salv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: salv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:30:42 2027 GMT\n  hsts: false\n- host: docs.salv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:30:42 2027 GMT\n  hsts: false\n- host: app.salv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:30:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: salv.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salv/security/salv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AML
- Financial Crime
- Compliance
- RegTech
- Sanctions Screening
- Transaction Monitoring
- Fraud Prevention
---
