---
api_specs:
- filename: trongrid-accounts-api-openapi.yml
  format: yaml
  label: TronGrid Accounts API
  slug: trongrid-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-accounts-api-openapi.yml
- filename: trongrid-assets-api-openapi.yml
  format: yaml
  label: TronGrid Assets API
  slug: trongrid-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-assets-api-openapi.yml
- filename: trongrid-blocks-api-openapi.yml
  format: yaml
  label: TronGrid Blocks API
  slug: trongrid-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-blocks-api-openapi.yml
- filename: trongrid-contracts-api-openapi.yml
  format: yaml
  label: TronGrid Contracts API
  slug: trongrid-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-contracts-api-openapi.yml
- filename: trongrid-transactions-api-openapi.yml
  format: yaml
  label: TronGrid Transactions API
  slug: trongrid-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-transactions-api-openapi.yml
- filename: trongrid-trc20-api-openapi.yml
  format: yaml
  label: TronGrid Trc20 API
  slug: trongrid-trc20-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-trc20-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trongrid.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: www.trongrid.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: api.shasta.trongrid.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TronGrid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TronGrid, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TronGrid
provider_slug: trongrid
slug: trongrid-domain-security
source_filename: trongrid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trongrid.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.shasta.trongrid.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: trongrid.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trongrid/security/trongrid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- Developer Tools
- Decentralized Applications
- TRON
- BTTC
---
