---
api_specs:
- filename: jito-streaming-asyncapi.yml
  format: yaml
  label: Jito Streaming Surfaces
  slug: jito-streaming
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/jito/asyncapi/jito-streaming-asyncapi.yml
- filename: jito-bundles-api-openapi.yml
  format: yaml
  label: Jito Labs Bundles API
  slug: jito-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jito/openapi/jito-bundles-api-openapi.yml
- filename: jito-tips-api-openapi.yml
  format: yaml
  label: Jito Labs Tips API
  slug: jito-tips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jito/openapi/jito-tips-api-openapi.yml
- filename: jito-transactions-api-openapi.yml
  format: yaml
  label: Jito Labs Transactions API
  slug: jito-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jito/openapi/jito-transactions-api-openapi.yml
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
  domain: jito.wtf
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: jito.network
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 10:35:12 2027 GMT
  host: jito.wtf
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 00:44:46 2027 GMT
  host: www.jito.network
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 23 11:13:26 2027 GMT
  host: docs.jito.wtf
  hsts: false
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
name: Jito Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jito Labs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Jito Labs
provider_slug: jito
slug: jito-domain-security
source_filename: jito-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jito.wtf\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 10:35:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.jito.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:44:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.jito.wtf\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 11:13:26 2027 GMT\n  hsts: false\ndomains:\n- domain: jito.wtf\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: jito.network\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jito/security/jito-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Solana
- MEV
- Block Engine
- Bundles
- Liquid Staking
- JitoSOL
- Restaking
- JTO
- DAO
- Validator
- Searcher
- Shred Stream
- Cryptocurrency
- DeFi
- Real-Time
---
