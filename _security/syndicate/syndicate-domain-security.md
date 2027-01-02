---
api_specs:
- filename: syndicate-api-key-manager-admin-api-openapi.yml
  format: yaml
  label: Syndicate api-key-manager > admin API
  slug: syndicate-api-key-manager-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syndicate/openapi/syndicate-api-key-manager-admin-api-openapi.yml
- filename: syndicate-call-api-openapi.yml
  format: yaml
  label: Syndicate Call API
  slug: syndicate-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syndicate/openapi/syndicate-call-api-openapi.yml
- filename: syndicate-transact-api-openapi.yml
  format: yaml
  label: Syndicate Transact API
  slug: syndicate-transact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syndicate/openapi/syndicate-transact-api-openapi.yml
- filename: syndicate-wallet-api-openapi.yml
  format: yaml
  label: Syndicate Wallet API
  slug: syndicate-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syndicate/openapi/syndicate-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: syndicate.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 03:19:31 2027 GMT
  host: syndicate.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 17:33:43 2027 GMT
  host: tc.docs.syndicate.io
  hsts: null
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
- host: api.syndicate.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Syndicate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Syndicate, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Syndicate
provider_slug: syndicate
slug: syndicate-domain-security
source_filename: syndicate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: syndicate.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 03:19:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: tc.docs.syndicate.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 17:33:43 2027 GMT\n  hsts: null\n- host: api.syndicate.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: syndicate.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/syndicate/security/syndicate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- Web3
- Ethereum
- Transaction
- Wallets
- EVM
- Infrastructure
- Signing
- Webhook
- Cryptography
---
