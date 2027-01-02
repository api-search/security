---
api_specs:
- filename: trioptima-cycles-api-openapi.yml
  format: yaml
  label: Trioptima Cycles API
  slug: trioptima-cycles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trioptima/openapi/trioptima-cycles-api-openapi.yml
- filename: trioptima-results-api-openapi.yml
  format: yaml
  label: Trioptima Results API
  slug: trioptima-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trioptima/openapi/trioptima-results-api-openapi.yml
- filename: trioptima-risk-api-openapi.yml
  format: yaml
  label: Trioptima Risk API
  slug: trioptima-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trioptima/openapi/trioptima-risk-api-openapi.yml
- filename: trioptima-trades-api-openapi.yml
  format: yaml
  label: Trioptima Trades API
  slug: trioptima-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trioptima/openapi/trioptima-trades-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: osttra.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
- bimi: false
  caa:
  - ;; connection timed out; no servers could be reached
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: triresolve.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 21:54:21 2027 GMT
  host: osttra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: triresolve.com
  https: false
  https_record:
    present: false
- host: rates.trireduce.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trioptima Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trioptima, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trioptima
provider_slug: trioptima
slug: trioptima-domain-security
source_filename: trioptima-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: osttra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 21:54:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: triresolve.com\n  https_record:\n    present: false\n  https: false\n- host: rates.trireduce.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: osttra.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: triresolve.com\n  dnssec: true\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trioptima/security/trioptima-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- CME Group
- Derivatives
- Financial Services
- OSTTRA
- Portfolio Compression
- Post-Trade Services
- Reconciliation
- Risk Management
---
