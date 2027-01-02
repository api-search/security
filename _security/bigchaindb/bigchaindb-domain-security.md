---
api_specs:
- filename: bigchaindb-assets-api-openapi.yml
  format: yaml
  label: Bigchaindb Assets API
  slug: bigchaindb-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigchaindb/openapi/bigchaindb-assets-api-openapi.yml
- filename: bigchaindb-blocks-api-openapi.yml
  format: yaml
  label: Bigchaindb Blocks API
  slug: bigchaindb-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigchaindb/openapi/bigchaindb-blocks-api-openapi.yml
- filename: bigchaindb-metadata-api-openapi.yml
  format: yaml
  label: Bigchaindb Metadata API
  slug: bigchaindb-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigchaindb/openapi/bigchaindb-metadata-api-openapi.yml
- filename: bigchaindb-outputs-api-openapi.yml
  format: yaml
  label: Bigchaindb Outputs API
  slug: bigchaindb-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigchaindb/openapi/bigchaindb-outputs-api-openapi.yml
- filename: bigchaindb-root-api-openapi.yml
  format: yaml
  label: Bigchaindb Root API
  slug: bigchaindb-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigchaindb/openapi/bigchaindb-root-api-openapi.yml
- filename: bigchaindb-transactions-api-openapi.yml
  format: yaml
  label: Bigchaindb Transactions API
  slug: bigchaindb-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigchaindb/openapi/bigchaindb-transactions-api-openapi.yml
- filename: bigchaindb-validators-api-openapi.yml
  format: yaml
  label: Bigchaindb Validators API
  slug: bigchaindb-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigchaindb/openapi/bigchaindb-validators-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: bigchaindb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ipdb.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: www.bigchaindb.com
  https: false
  https_record:
    present: false
- host: docs.bigchaindb.com
  https: false
  https_record:
    present: false
- host: test.ipdb.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bigchaindb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bigchaindb, probed live across 3 host(s) and 2 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Bigchaindb
provider_slug: bigchaindb
slug: bigchaindb-domain-security
source_filename: bigchaindb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bigchaindb.com\n  https_record:\n    present: false\n  https: false\n- host: docs.bigchaindb.com\n  https_record:\n    present: false\n  https: false\n- host: test.ipdb.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: bigchaindb.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ipdb.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bigchaindb/security/bigchaindb-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- Cryptocurrency
- Blockchain
- Database
- Decentralization
- Distributed Ledger
- Assets
- Immutability
---
