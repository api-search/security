---
api_specs:
- filename: babylon-labs-shared-api-openapi.yml
  format: yaml
  label: Babylon Labs Shared API
  slug: babylon-labs-shared-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/babylon-labs/openapi/babylon-labs-shared-api-openapi.yml
- filename: babylon-labs-apr-api-openapi.yml
  format: yaml
  label: Babylon Labs Apr API
  slug: babylon-labs-apr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/babylon-labs/openapi/babylon-labs-apr-api-openapi.yml
- filename: babylon-labs-delegation-api-openapi.yml
  format: yaml
  label: Babylon Labs Delegation API
  slug: babylon-labs-delegation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/babylon-labs/openapi/babylon-labs-delegation-api-openapi.yml
- filename: babylon-labs-delegations-api-openapi.yml
  format: yaml
  label: Babylon Labs Delegations API
  slug: babylon-labs-delegations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/babylon-labs/openapi/babylon-labs-delegations-api-openapi.yml
- filename: babylon-labs-finality-providers-api-openapi.yml
  format: yaml
  label: Babylon Labs Finality Providers API
  slug: babylon-labs-finality-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/babylon-labs/openapi/babylon-labs-finality-providers-api-openapi.yml
- filename: babylon-labs-global-params-api-openapi.yml
  format: yaml
  label: Babylon Labs Global Params API
  slug: babylon-labs-global-params-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/babylon-labs/openapi/babylon-labs-global-params-api-openapi.yml
- filename: babylon-labs-network-info-api-openapi.yml
  format: yaml
  label: Babylon Labs Network Info API
  slug: babylon-labs-network-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/babylon-labs/openapi/babylon-labs-network-info-api-openapi.yml
- filename: babylon-labs-prices-api-openapi.yml
  format: yaml
  label: Babylon Labs Prices API
  slug: babylon-labs-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/babylon-labs/openapi/babylon-labs-prices-api-openapi.yml
- filename: babylon-labs-staker-api-openapi.yml
  format: yaml
  label: Babylon Labs Staker API
  slug: babylon-labs-staker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/babylon-labs/openapi/babylon-labs-staker-api-openapi.yml
- filename: babylon-labs-stats-api-openapi.yml
  format: yaml
  label: Babylon Labs Stats API
  slug: babylon-labs-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/babylon-labs/openapi/babylon-labs-stats-api-openapi.yml
- filename: babylon-labs-unbonding-api-openapi.yml
  format: yaml
  label: Babylon Labs Unbonding API
  slug: babylon-labs-unbonding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/babylon-labs/openapi/babylon-labs-unbonding-api-openapi.yml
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
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: babylonlabs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 12:29:51 2027 GMT
  host: babylonlabs.io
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
- cert_expires: Feb  1 12:34:49 2027 GMT
  host: docs.babylonlabs.io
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
- cert_expires: Feb 22 20:38:21 2027 GMT
  host: staking-api.babylonlabs.io
  hsts: null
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
name: Babylon Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Babylon Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Babylon Labs
provider_slug: babylon-labs
slug: babylon-labs-domain-security
source_filename: babylon-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: babylonlabs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:29:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.babylonlabs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 12:34:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: staking-api.babylonlabs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 20:38:21 2027 GMT\n  hsts: null\ndomains:\n- domain: babylonlabs.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild\
  \ \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/babylon-labs/security/babylon-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Crypto Defi
- Bitcoin
- Bitcoin Staking
- Blockchain
- Cosmos
- Proof of Stake
- DeFi
- Staking
---
