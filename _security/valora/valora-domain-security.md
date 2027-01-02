---
api_specs:
- filename: valora-hooks-api-openapi.yml
  format: yaml
  label: Valora Hooks API
  slug: valora-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valora/openapi/valora-hooks-api-openapi.yml
- filename: valora-swaps-api-openapi.yml
  format: yaml
  label: Valora Swaps API
  slug: valora-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valora/openapi/valora-swaps-api-openapi.yml
- filename: valora-tokens-api-openapi.yml
  format: yaml
  label: Valora Tokens API
  slug: valora-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valora/openapi/valora-tokens-api-openapi.yml
- filename: valora-transactions-api-openapi.yml
  format: yaml
  label: Valora Transactions API
  slug: valora-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valora/openapi/valora-transactions-api-openapi.yml
- filename: valora-nfts-api-openapi.yml
  format: yaml
  label: Valora Nfts API
  slug: valora-nfts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valora/openapi/valora-nfts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: valora.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 23:29:27 2027 GMT
  host: valora.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 11:48:35 2027 GMT
  host: api.mainnet.valora.xyz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.alfajores.valora.xyz
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Valora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Valora, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Valora
provider_slug: valora
slug: valora-domain-security
source_filename: valora-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: valora.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:29:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mainnet.valora.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 11:48:35 2027 GMT\n  hsts: null\n- host: api.alfajores.valora.xyz\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: valora.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/valora/security/valora-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Cryptocurrency
- Wallets
- Payments
- DeFi
- Blockchain
- Celo
- Mobile
---
