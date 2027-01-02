---
api_specs:
- filename: adhdevaluations-fyi-admin-api-openapi.yml
  format: yaml
  label: ADHDEvaluations Admin API
  slug: adhdevaluations-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adhdevaluations-fyi/openapi/adhdevaluations-fyi-admin-api-openapi.yml
- filename: adhdevaluations-fyi-categories-api-openapi.yml
  format: yaml
  label: ADHDEvaluations Categories API
  slug: adhdevaluations-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adhdevaluations-fyi/openapi/adhdevaluations-fyi-categories-api-openapi.yml
- filename: adhdevaluations-fyi-listings-api-openapi.yml
  format: yaml
  label: ADHDEvaluations Listings API
  slug: adhdevaluations-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adhdevaluations-fyi/openapi/adhdevaluations-fyi-listings-api-openapi.yml
- filename: adhdevaluations-fyi-places-api-openapi.yml
  format: yaml
  label: ADHDEvaluations Places API
  slug: adhdevaluations-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adhdevaluations-fyi/openapi/adhdevaluations-fyi-places-api-openapi.yml
- filename: adhdevaluations-fyi-sources-api-openapi.yml
  format: yaml
  label: ADHDEvaluations Sources API
  slug: adhdevaluations-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adhdevaluations-fyi/openapi/adhdevaluations-fyi-sources-api-openapi.yml
- filename: adhdevaluations-fyi-stats-api-openapi.yml
  format: yaml
  label: ADHDEvaluations Stats API
  slug: adhdevaluations-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adhdevaluations-fyi/openapi/adhdevaluations-fyi-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adhdevaluations.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 08:52:23 2027 GMT
  host: adhdevaluations.fyi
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ADHDEvaluations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ADHDEvaluations, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ADHDEvaluations
provider_slug: adhdevaluations-fyi
slug: adhdevaluations-fyi-domain-security
source_filename: adhdevaluations-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adhdevaluations.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 08:52:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: adhdevaluations.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adhdevaluations-fyi/security/adhdevaluations-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ADHD
- Healthcare
- Directory
- Evaluation
- Providers
---
