---
api_specs:
- filename: overview
  format: yaml
  label: SimpleHash NFT & Token API
  slug: nft-api
  spec_type: OpenAPI
  url: https://docs.simplehash.com/reference/overview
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
  domain: simplehash.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 03:27:23 2027 GMT
  host: simplehash.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 16:02:50 2027 GMT
  host: api.simplehash.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SimpleHash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SimpleHash, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SimpleHash
provider_slug: simplehash
slug: simplehash-domain-security
source_filename: simplehash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simplehash.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:27:23 2027 GMT\n  hsts: null\n- host: api.simplehash.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 16:02:50 2027 GMT\n  hsts: null\ndomains:\n- domain: simplehash.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplehash/security/simplehash-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- NFT
- Blockchain
- Web3
- Cryptocurrency
- Tokens
- Metadata
- Multi-Chain
- Ethereum
- Solana
- Base
- Polygon
---
