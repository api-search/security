---
api_specs:
- filename: octav-airdrops-api-openapi.yml
  format: yaml
  label: Octav Airdrops API
  slug: octav-airdrops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-airdrops-api-openapi.yml
- filename: octav-approvals-api-openapi.yml
  format: yaml
  label: Octav Approvals API
  slug: octav-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-approvals-api-openapi.yml
- filename: octav-beacon-validators-api-openapi.yml
  format: yaml
  label: Octav Beacon Validators API
  slug: octav-beacon-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-beacon-validators-api-openapi.yml
- filename: octav-chains-api-openapi.yml
  format: yaml
  label: Octav Chains API
  slug: octav-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-chains-api-openapi.yml
- filename: octav-contract-protocol-api-openapi.yml
  format: yaml
  label: Octav Contract Protocol API
  slug: octav-contract-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-contract-protocol-api-openapi.yml
- filename: octav-credits-api-openapi.yml
  format: yaml
  label: Octav Credits API
  slug: octav-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-credits-api-openapi.yml
- filename: octav-nav-api-openapi.yml
  format: yaml
  label: Octav Nav API
  slug: octav-nav-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-nav-api-openapi.yml
- filename: octav-portfolio-api-openapi.yml
  format: yaml
  label: Octav Portfolio API
  slug: octav-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-portfolio-api-openapi.yml
- filename: octav-status-api-openapi.yml
  format: yaml
  label: Octav Status API
  slug: octav-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-status-api-openapi.yml
- filename: octav-sync-api-openapi.yml
  format: yaml
  label: Octav Sync API
  slug: octav-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-sync-api-openapi.yml
- filename: octav-tokens-api-openapi.yml
  format: yaml
  label: Octav Tokens API
  slug: octav-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-tokens-api-openapi.yml
- filename: octav-transactions-api-openapi.yml
  format: yaml
  label: Octav Transactions API
  slug: octav-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-transactions-api-openapi.yml
- filename: octav-virtual-users-api-openapi.yml
  format: yaml
  label: Octav Virtual Users API
  slug: octav-virtual-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-virtual-users-api-openapi.yml
- filename: octav-wallet-api-openapi.yml
  format: yaml
  label: Octav Wallet API
  slug: octav-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octav/openapi/octav-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "cloudflare.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: octav.fi
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 04:24:14 2027 GMT
  host: octav.fi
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
- cert_expires: Feb 22 04:24:14 2027 GMT
  host: docs.octav.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 04:24:14 2027 GMT
  host: api.octav.fi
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
name: Octav Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Octav, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Octav
provider_slug: octav
slug: octav-domain-security
source_filename: octav-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: octav.fi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 04:24:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.octav.fi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 04:24:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.octav.fi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 04:24:14 2027 GMT\n  hsts: null\ndomains:\n- domain: octav.fi\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"cloudflare.com\"\n  - 0 issuewild\
  \ \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/octav/security/octav-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Blockchain
- Portfolio
- DeFi
- Analytics
- Web3
- Financial Data
- Wallets
---
