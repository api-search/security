---
api_specs:
- filename: nano-accounts-api-openapi.yml
  format: yaml
  label: Nano Accounts API
  slug: nano-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nano/openapi/nano-accounts-api-openapi.yml
- filename: nano-blocks-api-openapi.yml
  format: yaml
  label: Nano Blocks API
  slug: nano-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nano/openapi/nano-blocks-api-openapi.yml
- filename: nano-keys-api-openapi.yml
  format: yaml
  label: Nano Keys API
  slug: nano-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nano/openapi/nano-keys-api-openapi.yml
- filename: nano-ledger-api-openapi.yml
  format: yaml
  label: Nano Ledger API
  slug: nano-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nano/openapi/nano-ledger-api-openapi.yml
- filename: nano-node-api-openapi.yml
  format: yaml
  label: Nano Node API
  slug: nano-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nano/openapi/nano-node-api-openapi.yml
- filename: nano-unit-conversion-api-openapi.yml
  format: yaml
  label: Nano Unit Conversion API
  slug: nano-unit-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nano/openapi/nano-unit-conversion-api-openapi.yml
- filename: nano-wallets-api-openapi.yml
  format: yaml
  label: Nano Wallets API
  slug: nano-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nano/openapi/nano-wallets-api-openapi.yml
- filename: nano-work-api-openapi.yml
  format: yaml
  label: Nano Work API
  slug: nano-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nano/openapi/nano-work-api-openapi.yml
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
  domain: nano.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 08:17:09 2027 GMT
  host: nano.org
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
- cert_expires: Jan 27 23:38:18 2027 GMT
  host: docs.nano.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nano Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nano, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nano
provider_slug: nano
slug: nano-domain-security
source_filename: nano-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nano.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 08:17:09 2027 GMT\n  hsts: false\n- host: docs.nano.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:38:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: nano.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nano/security/nano-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Payments
- Blockchain
- Feeless
- Instant Payments
- Digital Currency
---
