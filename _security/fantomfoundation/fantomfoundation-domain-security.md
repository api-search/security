---
api_specs:
- filename: fantomfoundation-account-api-openapi.yml
  format: yaml
  label: Fantomfoundation Account API
  slug: fantomfoundation-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-account-api-openapi.yml
- filename: fantomfoundation-block-api-openapi.yml
  format: yaml
  label: Fantomfoundation Block API
  slug: fantomfoundation-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-block-api-openapi.yml
- filename: fantomfoundation-delegator-api-openapi.yml
  format: yaml
  label: Fantomfoundation Delegator API
  slug: fantomfoundation-delegator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-delegator-api-openapi.yml
- filename: fantomfoundation-epoch-api-openapi.yml
  format: yaml
  label: Fantomfoundation Epoch API
  slug: fantomfoundation-epoch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-epoch-api-openapi.yml
- filename: fantomfoundation-latest-data-api-openapi.yml
  format: yaml
  label: Fantomfoundation latest data API
  slug: fantomfoundation-latest-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-latest-data-api-openapi.yml
- filename: fantomfoundation-staker-api-openapi.yml
  format: yaml
  label: Fantomfoundation Staker API
  slug: fantomfoundation-staker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-staker-api-openapi.yml
- filename: fantomfoundation-transaction-api-openapi.yml
  format: yaml
  label: Fantomfoundation Transaction API
  slug: fantomfoundation-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-transaction-api-openapi.yml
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
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: fantom.foundation
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 24 10:46:31 2027 GMT
  host: fantom.foundation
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
- cert_expires: Feb 24 05:38:11 2027 GMT
  host: docs.fantom.foundation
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
- host: 3.136.216.35
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fantomfoundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fantomfoundation, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Fantomfoundation
provider_slug: fantomfoundation
slug: fantomfoundation-domain-security
source_filename: fantomfoundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fantom.foundation\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 10:46:31 2027 GMT\n  hsts: false\n- host: docs.fantom.foundation\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 05:38:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: 3.136.216.35\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fantom.foundation\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild\
  \ \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fantomfoundation/security/fantomfoundation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- DeFi
- Cryptocurrency
- Open Source
- Ecosystem
---
