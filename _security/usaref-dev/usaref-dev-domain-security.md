---
api_specs:
- filename: usaref-dev-alerts-api-openapi.yml
  format: yaml
  label: USAREF Alerts API
  slug: usaref-dev-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-alerts-api-openapi.yml
- filename: usaref-dev-answers-api-openapi.yml
  format: yaml
  label: USAREF Answers API
  slug: usaref-dev-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-answers-api-openapi.yml
- filename: usaref-dev-certified-api-openapi.yml
  format: yaml
  label: USAREF Certified API
  slug: usaref-dev-certified-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-certified-api-openapi.yml
- filename: usaref-dev-discovery-api-openapi.yml
  format: yaml
  label: USAREF Discovery API
  slug: usaref-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-discovery-api-openapi.yml
- filename: usaref-dev-free-api-openapi.yml
  format: yaml
  label: USAREF Free API
  slug: usaref-dev-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-free-api-openapi.yml
- filename: usaref-dev-jobs-api-openapi.yml
  format: yaml
  label: USAREF Jobs API
  slug: usaref-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-jobs-api-openapi.yml
- filename: usaref-dev-keys-api-openapi.yml
  format: yaml
  label: USAREF Keys API
  slug: usaref-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-keys-api-openapi.yml
- filename: usaref-dev-reference-data-api-openapi.yml
  format: yaml
  label: USAREF Reference data API
  slug: usaref-dev-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-reference-data-api-openapi.yml
- filename: usaref-dev-x402-sellers-api-openapi.yml
  format: yaml
  label: USAREF x402 sellers API
  slug: usaref-dev-x402-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-x402-sellers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usaref.dev
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 21:01:17 2027 GMT
  host: usaref.dev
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
name: USAREF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for USAREF, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: USAREF
provider_slug: usaref-dev
slug: usaref-dev-domain-security
source_filename: usaref-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usaref.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:01:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usaref.dev\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usaref-dev/security/usaref-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Government
- Reference Data
- North America
---
