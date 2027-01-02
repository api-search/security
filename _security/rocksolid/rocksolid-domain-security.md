---
api_specs:
- filename: rocksolid-allocations-api-openapi.yml
  format: yaml
  label: RockSolid Allocations API
  slug: rocksolid-allocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocksolid/openapi/rocksolid-allocations-api-openapi.yml
- filename: rocksolid-performance-api-openapi.yml
  format: yaml
  label: RockSolid Performance API
  slug: rocksolid-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocksolid/openapi/rocksolid-performance-api-openapi.yml
- filename: rocksolid-vaults-api-openapi.yml
  format: yaml
  label: RockSolid Vaults API
  slug: rocksolid-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocksolid/openapi/rocksolid-vaults-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rocksolid.network
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 03:58:12 2027 GMT
  host: rocksolid.network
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
- cert_expires: Feb 12 19:27:20 2027 GMT
  host: docs.rocksolid.network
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
- cert_expires: Feb 15 01:32:50 2027 GMT
  host: app-integration.rocksolid.network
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RockSolid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RockSolid, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RockSolid
provider_slug: rocksolid
slug: rocksolid-domain-security
source_filename: rocksolid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rocksolid.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 03:58:12 2027 GMT\n  hsts: false\n- host: docs.rocksolid.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 19:27:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app-integration.rocksolid.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 01:32:50 2027 GMT\n  hsts: false\ndomains:\n- domain: rocksolid.network\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rocksolid/security/rocksolid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- DeFi
- Decentralized Finance
- Liquid Vaults
- Yield
- Staking
- Web3
- Blockchain
---
