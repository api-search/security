---
api_specs:
- filename: sequence-analytics-api-openapi.yml
  format: yaml
  label: Sequence Analytics API
  slug: sequence-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequence/openapi/sequence-analytics-api-openapi.yml
- filename: sequence-marketplace-api-openapi.yml
  format: yaml
  label: Sequence Marketplace API
  slug: sequence-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequence/openapi/sequence-marketplace-api-openapi.yml
- filename: sequence-public-api-openapi.yml
  format: yaml
  label: Sequence Public API
  slug: sequence-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequence/openapi/sequence-public-api-openapi.yml
- filename: sequence-rpc-api-openapi.yml
  format: yaml
  label: Sequence Rpc API
  slug: sequence-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequence/openapi/sequence-rpc-api-openapi.yml
- filename: sequence-secret-api-openapi.yml
  format: yaml
  label: Sequence Secret API
  slug: sequence-secret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequence/openapi/sequence-secret-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sequence.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sequence.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 00:32:03 2027 GMT
  host: sequence.xyz
  hsts: true
  hsts_max_age: 86400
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
- cert_expires: Feb 22 02:38:05 2027 GMT
  host: docs.sequence.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 17:07:44 2027 GMT
  host: mainnet-indexer.sequence.app
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sequence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sequence, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Sequence
provider_slug: sequence
slug: sequence-domain-security
source_filename: sequence-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sequence.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 00:32:03 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: docs.sequence.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 02:38:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mainnet-indexer.sequence.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:07:44 2027 GMT\n  hsts: null\ndomains:\n- domain: sequence.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sequence.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sequence/security/sequence-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Web3
- Blockchain
- Wallets
- Payments
- Cryptocurrency
- Indexer
- NFT
- Developer Platform
- Gaming
---
