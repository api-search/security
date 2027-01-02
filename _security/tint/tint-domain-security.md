---
api_specs:
- filename: tint-claims-api-openapi.yml
  format: yaml
  label: Tint Claims API
  slug: tint-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tint/openapi/tint-claims-api-openapi.yml
- filename: tint-decisions-api-openapi.yml
  format: yaml
  label: Tint Decisions API
  slug: tint-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tint/openapi/tint-decisions-api-openapi.yml
- filename: tint-policies-api-openapi.yml
  format: yaml
  label: Tint Policies API
  slug: tint-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tint/openapi/tint-policies-api-openapi.yml
- filename: tint-programs-api-openapi.yml
  format: yaml
  label: Tint Programs API
  slug: tint-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tint/openapi/tint-programs-api-openapi.yml
- filename: tint-questionnaires-api-openapi.yml
  format: yaml
  label: Tint Questionnaires API
  slug: tint-questionnaires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tint/openapi/tint-questionnaires-api-openapi.yml
- filename: tint-quotes-api-openapi.yml
  format: yaml
  label: Tint Quotes API
  slug: tint-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tint/openapi/tint-quotes-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: tint.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: www.tint.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 22:49:25 2027 GMT
  host: docs.tint.ai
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
- cert_expires: Mar 12 11:25:45 2027 GMT
  host: api.tint.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tint, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Tint
provider_slug: tint
slug: tint-domain-security
source_filename: tint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tint.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.tint.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:49:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tint.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 11:25:45 2027 GMT\n  hsts: null\ndomains:\n- domain: tint.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tint/security/tint-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Insurance
- Embedded Insurance
- Insurtech
- Insurance As A Service
- Protection
---
