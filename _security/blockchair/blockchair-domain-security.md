---
api_specs:
- filename: blockchair-address-dashboards-api-openapi.yml
  format: yaml
  label: Blockchair Address Dashboards API
  slug: blockchair-address-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchair/openapi/blockchair-address-dashboards-api-openapi.yml
- filename: blockchair-block-dashboards-api-openapi.yml
  format: yaml
  label: Blockchair Block Dashboards API
  slug: blockchair-block-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchair/openapi/blockchair-block-dashboards-api-openapi.yml
- filename: blockchair-broadcast-api-openapi.yml
  format: yaml
  label: Blockchair Broadcast API
  slug: blockchair-broadcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchair/openapi/blockchair-broadcast-api-openapi.yml
- filename: blockchair-outputs-database-api-openapi.yml
  format: yaml
  label: Blockchair Outputs Database API
  slug: blockchair-outputs-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchair/openapi/blockchair-outputs-database-api-openapi.yml
- filename: blockchair-raw-data-api-openapi.yml
  format: yaml
  label: Blockchair Raw Data API
  slug: blockchair-raw-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchair/openapi/blockchair-raw-data-api-openapi.yml
- filename: blockchair-stats-api-openapi.yml
  format: yaml
  label: Blockchair Stats API
  slug: blockchair-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchair/openapi/blockchair-stats-api-openapi.yml
- filename: blockchair-transaction-dashboards-api-openapi.yml
  format: yaml
  label: Blockchair Transaction Dashboards API
  slug: blockchair-transaction-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchair/openapi/blockchair-transaction-dashboards-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:admin@blockchair.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blockchair.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 20 14:17:13 2027 GMT
  host: blockchair.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 05:50:16 2027 GMT
  host: api.blockchair.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Blockchair Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blockchair, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Blockchair
provider_slug: blockchair
slug: blockchair-domain-security
source_filename: blockchair-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blockchair.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:17:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.blockchair.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 10 05:50:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: blockchair.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:admin@blockchair.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blockchair/security/blockchair-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- Cryptocurrency
- Explorer
- Bitcoin
- Ethereum
- On-Chain Data
---
