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
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: fantom.foundation
  spf: true
hosts:
- cert_expires: May 24 10:46:31 2027 GMT
  host: fantom.foundation
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fantomfoundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fantomfoundation, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Fantomfoundation
provider_slug: fantomfoundation
slug: fantomfoundation-domain-security
source_filename: fantomfoundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fantom.foundation\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 10:46:31 2027 GMT\n  hsts: false\ndomains:\n- domain: fantom.foundation\n  dnssec: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fantomfoundation/security/fantomfoundation-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Blockchain
- DeFi
- Cryptocurrency
- Open Source
- Ecosystem
---
