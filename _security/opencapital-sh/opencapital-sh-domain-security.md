---
api_specs:
- filename: opencapital-sh-business-profiles-api-openapi.yml
  format: yaml
  label: OpenCapital Business profiles API
  slug: opencapital-sh-business-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-business-profiles-api-openapi.yml
- filename: opencapital-sh-companies-api-openapi.yml
  format: yaml
  label: OpenCapital Companies API
  slug: opencapital-sh-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-companies-api-openapi.yml
- filename: opencapital-sh-filings-api-openapi.yml
  format: yaml
  label: OpenCapital Filings API
  slug: opencapital-sh-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-filings-api-openapi.yml
- filename: opencapital-sh-metrics-and-segments-api-openapi.yml
  format: yaml
  label: OpenCapital Metrics and segments API
  slug: opencapital-sh-metrics-and-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-metrics-and-segments-api-openapi.yml
- filename: opencapital-sh-reported-earnings-api-openapi.yml
  format: yaml
  label: OpenCapital Reported earnings API
  slug: opencapital-sh-reported-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-reported-earnings-api-openapi.yml
- filename: opencapital-sh-screening-api-openapi.yml
  format: yaml
  label: OpenCapital Screening API
  slug: opencapital-sh-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-screening-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opencapital.sh
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 15:48:49 2027 GMT
  host: www.opencapital.sh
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
- cert_expires: Feb 24 15:48:49 2027 GMT
  host: api.opencapital.sh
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenCapital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenCapital, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: OpenCapital
provider_slug: opencapital-sh
slug: opencapital-sh-domain-security
source_filename: opencapital-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opencapital.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 15:48:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.opencapital.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 15:48:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: opencapital.sh\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: false\n  txt_verifications:\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opencapital-sh/security/opencapital-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- SEC Filings
- Financial Data
- Earnings
- Company screener
---
