---
api_specs:
- filename: art-blocks-generator-api-openapi.yml
  format: yaml
  label: Art Blocks Generator API
  slug: art-blocks-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/art-blocks/openapi/art-blocks-generator-api-openapi.yml
- filename: art-blocks-media-api-openapi.yml
  format: yaml
  label: Art Blocks Media API
  slug: art-blocks-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/art-blocks/openapi/art-blocks-media-api-openapi.yml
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
  domain: artblocks.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jan 21 17:08:06 2027 GMT
  host: www.artblocks.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 08:39:19 2027 GMT
  host: docs.artblocks.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:38:13 2027 GMT
  host: data.artblocks.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Art Blocks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Art Blocks, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Art Blocks
provider_slug: art-blocks
slug: art-blocks-domain-security
source_filename: art-blocks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.artblocks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 17:08:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.artblocks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 08:39:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: data.artblocks.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:38:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: artblocks.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/art-blocks/security/art-blocks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Generative Art
- NFT
- On-Chain Art
- Blockchain
- Ethereum
- Arbitrum
- Base
- GraphQL
- Token Metadata
- Web3
- Smart Contracts
- The Graph
- MCP
- A2A
---
