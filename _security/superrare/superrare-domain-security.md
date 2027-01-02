---
api_specs:
- filename: superrare-collections-api-openapi.yml
  format: yaml
  label: SuperRare Collections API
  slug: superrare-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superrare/openapi/superrare-collections-api-openapi.yml
- filename: superrare-media-api-openapi.yml
  format: yaml
  label: SuperRare Media API
  slug: superrare-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superrare/openapi/superrare-media-api-openapi.yml
- filename: superrare-merkle-roots-api-openapi.yml
  format: yaml
  label: SuperRare Merkle Roots API
  slug: superrare-merkle-roots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superrare/openapi/superrare-merkle-roots-api-openapi.yml
- filename: superrare-tokens-api-openapi.yml
  format: yaml
  label: SuperRare Tokens API
  slug: superrare-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superrare/openapi/superrare-tokens-api-openapi.yml
- filename: superrare-users-api-openapi.yml
  format: yaml
  label: SuperRare Users API
  slug: superrare-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superrare/openapi/superrare-users-api-openapi.yml
- filename: superrare-nfts-api-openapi.yml
  format: yaml
  label: SuperRare NF Ts API
  slug: superrare-nfts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superrare/openapi/superrare-nfts-api-openapi.yml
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
  domain: superrare.com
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
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rare.xyz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - openai
hosts:
- host: developer.superrare.com
  https: false
  https_record:
    present: false
- cert_expires: Feb 12 18:29:08 2027 GMT
  host: superrare.com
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
- host: beta.rare.xyz
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SuperRare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SuperRare, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SuperRare
provider_slug: superrare
slug: superrare-domain-security
source_filename: superrare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.superrare.com\n  https_record:\n    present: false\n  https: false\n- host: superrare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:29:08 2027 GMT\n  hsts: false\n- host: beta.rare.xyz\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: superrare.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: rare.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - openai\n  mx: 0\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superrare/security/superrare-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- NFT
- Digital Art
- Marketplace
- Ethereum
- Blockchain
- Auctions
- Collectibles
---
