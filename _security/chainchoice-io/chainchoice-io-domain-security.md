---
api_specs:
- filename: chainchoice-io-compliance-api-openapi.yml
  format: yaml
  label: ChainChoice Compliance API
  slug: chainchoice-io-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-compliance-api-openapi.yml
- filename: chainchoice-io-partners-api-openapi.yml
  format: yaml
  label: ChainChoice Partners API
  slug: chainchoice-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-partners-api-openapi.yml
- filename: chainchoice-io-published-data-api-openapi.yml
  format: yaml
  label: ChainChoice Published data API
  slug: chainchoice-io-published-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-published-data-api-openapi.yml
- filename: chainchoice-io-receipts-api-openapi.yml
  format: yaml
  label: ChainChoice Receipts API
  slug: chainchoice-io-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-receipts-api-openapi.yml
- filename: chainchoice-io-recommendations-api-openapi.yml
  format: yaml
  label: ChainChoice Recommendations API
  slug: chainchoice-io-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-recommendations-api-openapi.yml
- filename: chainchoice-io-signed-documents-api-openapi.yml
  format: yaml
  label: ChainChoice Signed documents API
  slug: chainchoice-io-signed-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainchoice-io/openapi/chainchoice-io-signed-documents-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chainchoice.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 04:21:24 2027 GMT
  host: chainchoice.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ChainChoice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChainChoice, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ChainChoice
provider_slug: chainchoice-io
slug: chainchoice-io-domain-security
source_filename: chainchoice-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chainchoice.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 04:21:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chainchoice.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chainchoice-io/security/chainchoice-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Comparison
- Rankings
- Recommendations
- MCP
- Open Data
- Digital Assets
---
