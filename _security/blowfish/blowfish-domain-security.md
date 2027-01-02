---
api_specs:
- filename: blowfish-download-blocklist-api-openapi.yml
  format: yaml
  label: Blowfish Download blocklist API
  slug: blowfish-download-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blowfish/openapi/blowfish-download-blocklist-api-openapi.yml
- filename: blowfish-scan-domain-api-openapi.yml
  format: yaml
  label: Blowfish Scan domain API
  slug: blowfish-scan-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blowfish/openapi/blowfish-scan-domain-api-openapi.yml
- filename: blowfish-scan-message-api-openapi.yml
  format: yaml
  label: Blowfish Scan message API
  slug: blowfish-scan-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blowfish/openapi/blowfish-scan-message-api-openapi.yml
- filename: blowfish-scan-transaction-api-openapi.yml
  format: yaml
  label: Blowfish Scan transaction API
  slug: blowfish-scan-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blowfish/openapi/blowfish-scan-transaction-api-openapi.yml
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
  dnssec_validated: false
  domain: blowfish.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: blowfish.xyz
  https: false
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
- host: docs.blowfish.xyz
  https: false
  https_record:
    present: false
- host: api.blowfish.xyz
  https: false
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blowfish Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blowfish, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Blowfish
provider_slug: blowfish
slug: blowfish-domain-security
source_filename: blowfish-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blowfish.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: false\n- host: docs.blowfish.xyz\n  https_record:\n    present: false\n  https: false\n- host: api.blowfish.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: false\ndomains:\n- domain: blowfish.xyz\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blowfish/security/blowfish-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- Security
- Web3
- Blockchain
- Wallets
- Transaction Scanning
- Fraud Prevention
- Cryptocurrency
---
