---
api_specs:
- filename: vybenetwork-com-markets-api-openapi.yml
  format: yaml
  label: Vybe Network Markets API
  slug: vybenetwork-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-markets-api-openapi.yml
- filename: vybenetwork-com-oracle-pyth-api-openapi.yml
  format: yaml
  label: Vybe Network Oracle (Pyth) API
  slug: vybenetwork-com-oracle-pyth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-oracle-pyth-api-openapi.yml
- filename: vybenetwork-com-programs-api-openapi.yml
  format: yaml
  label: Vybe Network Programs API
  slug: vybenetwork-com-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-programs-api-openapi.yml
- filename: vybenetwork-com-reference-metadata-api-openapi.yml
  format: yaml
  label: Vybe Network Reference (Metadata) API
  slug: vybenetwork-com-reference-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-reference-metadata-api-openapi.yml
- filename: vybenetwork-com-tokens-api-openapi.yml
  format: yaml
  label: Vybe Network Tokens API
  slug: vybenetwork-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-tokens-api-openapi.yml
- filename: vybenetwork-com-trades-transfers-api-openapi.yml
  format: yaml
  label: Vybe Network Trades & Transfers API
  slug: vybenetwork-com-trades-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-trades-transfers-api-openapi.yml
- filename: vybenetwork-com-trading-api-openapi.yml
  format: yaml
  label: Vybe Network Trading API
  slug: vybenetwork-com-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-trading-api-openapi.yml
- filename: vybenetwork-com-utilities-api-openapi.yml
  format: yaml
  label: Vybe Network Utilities API
  slug: vybenetwork-com-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-utilities-api-openapi.yml
- filename: vybenetwork-com-wallets-api-openapi.yml
  format: yaml
  label: Vybe Network Wallets API
  slug: vybenetwork-com-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-wallets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: vybenetwork.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vybenetwork.xyz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 14:12:58 2027 GMT
  host: vybenetwork.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 15:30:30 2027 GMT
  host: docs.vybenetwork.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 07:28:14 2027 GMT
  host: api.vybenetwork.xyz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vybe Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vybe Network, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vybe Network
provider_slug: vybenetwork-com
slug: vybenetwork-com-domain-security
source_filename: vybenetwork-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vybenetwork.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 14:12:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.vybenetwork.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 15:30:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vybenetwork.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 07:28:14 2027 GMT\n  hsts: null\ndomains:\n- domain: vybenetwork.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vybenetwork.xyz\n\
  \  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vybenetwork-com/security/vybenetwork-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Solana
- Blockchain
- Data
- Finance
---
