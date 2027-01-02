---
api_specs:
- filename: blockstream-addresses-api-openapi.yml
  format: yaml
  label: Blockstream Addresses API
  slug: blockstream-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstream/openapi/blockstream-addresses-api-openapi.yml
- filename: blockstream-assets-api-openapi.yml
  format: yaml
  label: Blockstream Assets API
  slug: blockstream-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstream/openapi/blockstream-assets-api-openapi.yml
- filename: blockstream-blocks-api-openapi.yml
  format: yaml
  label: Blockstream Blocks API
  slug: blockstream-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstream/openapi/blockstream-blocks-api-openapi.yml
- filename: blockstream-fee-estimates-api-openapi.yml
  format: yaml
  label: Blockstream Fee Estimates API
  slug: blockstream-fee-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstream/openapi/blockstream-fee-estimates-api-openapi.yml
- filename: blockstream-mempool-api-openapi.yml
  format: yaml
  label: Blockstream Mempool API
  slug: blockstream-mempool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstream/openapi/blockstream-mempool-api-openapi.yml
- filename: blockstream-mining-api-openapi.yml
  format: yaml
  label: Blockstream Mining API
  slug: blockstream-mining-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstream/openapi/blockstream-mining-api-openapi.yml
- filename: blockstream-transactions-api-openapi.yml
  format: yaml
  label: Blockstream Transactions API
  slug: blockstream-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstream/openapi/blockstream-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: blockstream.info
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 10:14:47 2027 GMT
  host: blockstream.info
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Blockstream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blockstream, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Blockstream
provider_slug: blockstream
slug: blockstream-domain-security
source_filename: blockstream-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blockstream.info\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 10:14:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blockstream.info\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blockstream/security/blockstream-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Bitcoin
- Blockchain
- Cryptocurrency
- Block Explorer
- Financial Services
- Infrastructure
---
