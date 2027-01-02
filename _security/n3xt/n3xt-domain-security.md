---
api_specs:
- filename: n3xt-approvals-api-openapi.yml
  format: yaml
  label: N3XT Approvals API
  slug: n3xt-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n3xt/openapi/n3xt-approvals-api-openapi.yml
- filename: n3xt-businesses-api-openapi.yml
  format: yaml
  label: N3XT Businesses API
  slug: n3xt-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n3xt/openapi/n3xt-businesses-api-openapi.yml
- filename: n3xt-contacts-api-openapi.yml
  format: yaml
  label: N3XT Contacts API
  slug: n3xt-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n3xt/openapi/n3xt-contacts-api-openapi.yml
- filename: n3xt-ndd-routes-api-openapi.yml
  format: yaml
  label: N3XT Ndd Routes API
  slug: n3xt-ndd-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n3xt/openapi/n3xt-ndd-routes-api-openapi.yml
- filename: n3xt-payments-api-openapi.yml
  format: yaml
  label: N3XT Payments API
  slug: n3xt-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n3xt/openapi/n3xt-payments-api-openapi.yml
- filename: n3xt-programmable-api-openapi.yml
  format: yaml
  label: N3XT Programmable API
  slug: n3xt-programmable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n3xt/openapi/n3xt-programmable-api-openapi.yml
- filename: n3xt-system-api-openapi.yml
  format: yaml
  label: N3XT System API
  slug: n3xt-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n3xt/openapi/n3xt-system-api-openapi.yml
- filename: n3xt-transfers-api-openapi.yml
  format: yaml
  label: N3XT Transfers API
  slug: n3xt-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n3xt/openapi/n3xt-transfers-api-openapi.yml
- filename: n3xt-users-api-openapi.yml
  format: yaml
  label: N3XT Users API
  slug: n3xt-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n3xt/openapi/n3xt-users-api-openapi.yml
- filename: n3xt-wallets-api-openapi.yml
  format: yaml
  label: N3XT Wallets API
  slug: n3xt-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n3xt/openapi/n3xt-wallets-api-openapi.yml
- filename: n3xt-audit-trail-api-openapi.yml
  format: yaml
  label: N3XT Audit Trail API
  slug: n3xt-audit-trail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n3xt/openapi/n3xt-audit-trail-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: n3xt.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - miro
  - slack
hosts:
- cert_expires: Feb 20 02:46:13 2027 GMT
  host: n3xt.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 23:11:22 2027 GMT
  host: helpcenter.n3xt.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 09:12:19 2027 GMT
  host: openapi.n3xt.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: N3XT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for N3XT, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: N3XT
provider_slug: n3xt
slug: n3xt-domain-security
source_filename: n3xt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: n3xt.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 02:46:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: helpcenter.n3xt.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:11:22 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: openapi.n3xt.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 09:12:19 2027 GMT\n  hsts: null\ndomains:\n- domain: n3xt.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild\
  \ \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - miro\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/n3xt/security/n3xt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Banking
- Payments
- Stablecoins
- Fintech
- Blockchain
- MCP
---
